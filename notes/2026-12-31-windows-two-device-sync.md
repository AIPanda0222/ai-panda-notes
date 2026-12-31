# Windows 台式机和笔记本怎么安全互通并双向同步指定目录？

作者：AI_Panda｜2026-12-31

如果台式机在办公室、笔记本在家，想让两台电脑共享一个项目文件夹，不一定要把所有文件上传到网盘。一个办法是用 Tailscale 建加密专网，再用 Syncthing 同步指定目录。两者解决的是不同的问题：专网让设备互相可达，同步工具负责配对和文件变化。

## 1. 先证明能找到对方，再验证同步端口

两台 Windows 先按官方安装说明加入同一获准专网，分别在终端运行 `tailscale ip -4` 获取自己的专网 IPv4，再用 `tailscale ping` 加对端的实际专网地址，两端反向各测一次。

有 pong 表示此次探测收到回复，不表示所有 TCP 服务都可访问。Tailscale 可以直连，也可能使用中继；两类路径都是加密的，但性能不同。想确认是否直连，先与对端产生通信（例如 `tailscale ping`），再运行 `tailscale status`。有流量时对端显示 active，并标出 direct、relay 或 peer-relay；idle 或 `-` 不能据此判断直连还是中继。也可直接看本次 `tailscale ping` 的路径输出，而不是只看 IP。

按公开双机教程的 A1 → B1–B5 操作即可传文件，不需要为了这一任务额外开启 SSH。先确认两台 Syncthing 程序运行、本机 GUI 仅监听 127.0.0.1:8384，再按教程使用本机专网地址监听 TCP 22000。专网访问策略和 Windows 防火墙都应限定获准的对端及所需端口，不把管理页面或同步服务公开到互联网；保留既有业务规则，不关闭整个防火墙。教程的专网专用模式还关闭 Syncthing 自身发现、NAT 穿透与中继并手动指定对端专网地址。这不等于强制底层 Tailscale 一定直连。

在两端分别用 PowerShell 的 `Test-NetConnection <对端专网IP> -Port 22000`（先替换尖括号和其中的代称）检查目标 TCP 端口。两个方向都显示 `TcpTestSucceeded : True` 再继续。

## 2. 配对设备，再配对文件夹

在 Syncthing 两边核对并相互添加对方的 Device ID，使用对应专网地址。Device ID 确认对方身份，IP 指向连接位置；设备在线还不代表已共享目录。

第一次各自新建一个空测试目录 SyncLab（同名已存在则另建），用相同的 Folder ID 配成一组，在另一端接受共享邀请，类型均设为“发送和接收”。真实本地路径可以不同，但文件夹 ID 必须对应。不要直接把整个磁盘、用户目录、SSH 私钥或客户资料设为共享目录。

双向同步会传播新增、修改及删除，不是独立备份。Syncthing 的文件版本保留默认关闭，每个设备的每个文件夹单独设置，启用后保存的是来自其他设备的替换或删除前的旧版本，并不自动保存在本机主动修改或删除前的版本。正式资料先做好独立且可恢复的备份；同时编辑同一文件可能产生冲突副本，先保留并比较内容，不能擅自覆盖或删除。若另外需要用智能体远程执行命令，再单独按第一章配置 SSH，只传授权公钥（.pub），私钥留在连接发起端，核对主机指纹和最小授权范围。

## 3. 用两个文件实际验收，而不是只看“已连接”

以下是假设的验收练习，不是对真实设备的测试记录。两台电脑都在各自的空测试目录操作。

| 要检查什么 | 操作与预期 |
| --- | --- |
| 笔记本 → 台式机 | 笔记本新建 from-laptop.txt，台式机实际打开并读到内容 |
| 台式机 → 笔记本 | 台式机新建 from-desktop.txt，笔记本实际打开并读到内容 |
| 同名文件内容 | 两端分别计算每个同名文件 SHA-256，结果对应一致 |
| 修改传播 | 只在一端修改一份测试文件，等另一端更新，再核内容及哈希 |
| 独立备份 | 删除前将准备删除的测试文件备份到独立位置，保存删除前的哈希 |
| 删除传播 | 只删除确认可丢弃且已备份的测试文件，等待另一端同步，核实删除；不对正式资料做此练习 |
| 独立备份恢复（另验） | 两端同步删除后，从备份恢复到非同步目录，核对删除前的哈希 |

例如在两端各自在 PowerShell 中进入自己的 SyncLab，然后执行：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\from-laptop.txt'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\from-desktop.txt'
```

比较对应的 Hash，不是比较两个不同文件的 Hash。修改后重新对照，等待同步状态更新，再检查另一端实际内容。哈希相同只表示这些被检查文件内容一致，不代表整个磁盘或未来同步永远一致。两端文件一起消失，证明此次删除同步成功，不证明能恢复。若没有独立备份或未完成恢复演练，应将恢复能力标为未核验。

## 4. 根据卡点分层排查

- 专网探测没回复：查在线状态、登录与获准网络，不盲目关闭防火墙。
- 专网探测通过但 TCP 22000 不通：查目标监听地址、Syncthing 运行状态及对端允许范围。
- TCP 通但设备未连接：核对双方 Device ID 和地址。
- 设备已连接但看不到文件：查共享邀请是否接受、Folder ID 是否一致、文件是否实际放入共享路径。等同步完成再验收；不能访问或未检查的项目写明未核验。

用明确的状态与文件证据来判定，远比一句“我已经连好了”可靠。公开教程中的地址都是代称，自己的实际设备地址、用户名和凭据不必发给他人。

## 公开参考

- [Windows 双机互联与文件同步入门](https://github.com/AIPanda0222/windows-remote-collaboration)
- [专网互联与 SSH（文件同步只需 A1）](https://github.com/AIPanda0222/windows-remote-collaboration/blob/main/01-muse-ssh.md)
- [双向文件同步 B1–B5](https://github.com/AIPanda0222/windows-remote-collaboration/blob/main/02-syncthing.md)
- [Tailscale 连接类型](https://tailscale.com/docs/reference/connection-types)
- [Tailscale CLI：status](https://tailscale.com/docs/reference/tailscale-cli#status)
- [Syncthing 官方入门](https://docs.syncthing.net/intro/getting-started.html)
- [Syncthing 同步和冲突](https://docs.syncthing.net/users/syncing.html)
- [Syncthing 文件版本保留](https://docs.syncthing.net/users/versioning.html)
- [Microsoft Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)
