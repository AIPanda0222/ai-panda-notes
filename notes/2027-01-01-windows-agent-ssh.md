# 两台 Windows 加入专网后，怎么安全配置 OpenSSH 让 AI 远程执行命令？

作者：AI_Panda｜2027-01-01

两台电脑能互相同步文件，不代表 AI 已经能登录并执行命令。如果只需要 Syncthing 传文件，不必开启 SSH。若确实需要让支持 SSH 的智能体在指定的 Windows 电脑上执行任务，可以按照公开双机教程分层配置：网络可达、服务监听、身份验证、任务权限、实际验收。

## 1. AI 从哪里连接，决定防火墙该放行谁

先确认两台 Windows 已加入获准的 Tailscale 专网。更重要的是确认智能体执行环境能否访问这个网络，而不是假定云端 AI 能直接访问本地磁盘。

- 智能体执行环境可加入专网：确认它自己的专网地址。
- 平台提供获准的 SSH 代理接入：向平台确认代理命令以及目标 Windows 实际看到的来源地址，保留平台要求的连接方式。
- 两种方式都没有证实：暂时不能判定智能体能远程访问；不靠开放公网端口来补救。

来源地址、目标地址、账号分别记录在私人工作台。以下以新建的隔离实验配置、普通本地账号为例，不能直接覆盖现有业务 SSH 或防火墙规则。若只能远程操作目标电脑，先确保有本地恢复途径再修改配置。

## 2. Windows 接收登录的一侧：服务、端口和公钥分开核对

在两台 Windows 本地依次按公开教程 A3–A6 操作。

1. 确认安装了 OpenSSH Server。首次安装可能自动生成允许 TCP 22 入站的宽范围规则；初始化期间确保服务未向网络开放。若新安装后尚无配置文件，按教程在入站阻止时本地启动服务生成默认配置和主机密钥，再停止服务。
2. 在专网访问策略和 Windows 防火墙中按所需的对端来源、自己的专网地址及 TCP 22 准备最小允许范围。新实验的入站允许规则先保持禁用，核对有效策略确实未让实验服务提前可达；单独加窄规则并不等于原有宽规则已失效。保留与实验无关的业务配置，若无法安全隔离则停止，不关闭整机防火墙。
3. 只把智能体自己的授权公钥（通常是 .pub 文件内容）放到目标普通账号的 `.ssh/authorized_keys` 中，保留其他合法授权；私钥和口令留在连接发起端。管理员账号默认使用另一文件 `%ProgramData%\ssh\administrators_authorized_keys`，有专门的文件权限要求；入门优先普通账号，不盲目提权。
4. 按教程在本地备份 `sshd_config`，检查允许账号及公钥认证设置。针对独立新实验，使用公钥认证、禁用密码登录并限定获准普通账号。微软文档要求 AllowUsers 等账号规则使用小写。修改前保留本地恢复路径；配置语法检查通过后先在本地启动或重启服务，使预期设置生效，再启用为实验准备的限定来源入站规则，核对实际放行范围，并用新会话验证身份认证。保存配置不等于运行中的服务已加载新设置。

配置检查示例（在安装 Windows 自带 OpenSSH 后、管理员 PowerShell 中执行；对实际生效的配置检查）：

```powershell
& "$env:WINDIR\System32\OpenSSH\sshd.exe" -t
```

没有错误仅说明配置检查通过，不证明登录成功，也不代表 AI 有权访问所有资料。以普通账号登录仍有该账号的 Windows 文件权限；要做特定项目，另限制账号可访问的目录，并在任务中明确只读或获准写入范围。不要用提示词代替系统权限。

## 3. 两种公钥别混淆：用户身份与主机身份

用户公钥用于目标电脑识别连接发起者；主机公钥指纹用于发起者确认连接的目标电脑是谁。两台 Windows 各自从本地取得所用主机密钥类型对应的公钥指纹。第一次连接时，通过可信途径逐一核对指纹，只有一致才确认。指纹改变时先停止，重新从本地核对，不要无条件接受，也不要为了让连接成功而关闭主机身份检查。

在智能体执行端为两台电脑分别配置 SSH Host 别名，从实际地址和普通账号填入 HostName、User，选择对应身份。如果平台需要受信的 ProxyCommand，保留正确代理设置。独立测试可使用单独的 SSH 配置文件，不覆盖旧配置。

例如假设独立配置文件为 windows-lab-ssh.conf，别名为 lab-desktop 和 lab-laptop，在有 OpenSSH 客户端的智能体执行环境中执行（命令示例用相对文件路径，先切换到实际配置文件目录）：

```text
ssh -G -F windows-lab-ssh.conf lab-desktop
ssh -G -F windows-lab-ssh.conf lab-laptop
```

核对解析后的 hostname、user、port、代理及跳板配置。该命令只展示生效配置，不代表网络已连通。需要新连接时，按教程使用 `ssh -S none -F windows-lab-ssh.conf lab-desktop`，然后对笔记本同样操作；不复用旧共享 SSH 连接。若平台不暴露 SSH 客户端，则按它实际提供的连接入口测试。

## 4. 用假设的验收卡区分连接、身份与任务权限

以下都是虚构的预期结果，不是对真实设备或智能体的测试记录。在已授权的实验账号远程登录后，先运行只读身份检查：

```text
hostname
whoami
cmd /d /c set SSH_CONNECTION
```

最后一项显示 SSH 连接两端地址和端口，可能是平台代理实际出口。验证时对照预先记录的设备、账号、来源；不要公开原始输出。再由人预先准备两个仅含无意义文本的测试文件，分别放在普通实验账号获准读取的测试目录和明确无读取权限的测试目录，确认两文件在测试前均存在。用同一已核身份的账号只读检查这两处，不搜索其他目录，也不访问真实资料。

| 假设情形 | 如何判定 |
| --- | --- |
| 连接 lab-desktop 后显示台式机和预期普通账号，来源匹配 | 本次目标与账号检查通过 |
| 连接 lab-laptop 后却返回台式机名 | 目标错误，停止；核对别名、配置与主机身份 |
| 在获准且方便的情况下，笔记本离线后新连 lab-desktop 成功，身份和来源也匹配 | 对此次不经笔记本的 SSH 接入提供证据 |
| 获准测试文件可读，另一已知存在的测试文件返回访问被拒绝 | 本次这两处权限边界符合预期；若不应可读的文件可读则失败，仅返回找不到文件不计通过 |
| 只有 IP 能 ping 通，未实际完成 SSH 身份检查 | SSH 尚未核验 |

“不经笔记本跳板”不等于底层网络一定点对点直连，Tailscale 仍可能采用中继。分别判断 SSH 调用路径与 Tailscale 连接类型。若无法让笔记本安全离线，或未新建连接，不声称已经验证独立性。不要为这个练习关闭正在运行的生产设备。两处文件的读权限测试也不证明所有未授权路径都被阻止、或写权限已受限；只读任务须另核有效写权限，可在隔离测试目录检查，不对正式文件试写。

遇到超时，按顺序查执行环境可达性、目标监听与防火墙；公钥被拒绝，查账号、身份文件与授权文件权限；主机指纹不符先停止。连接成功后也仅执行本次获准命令。真正的目标是证据能说明 AI 连到了哪台机器、以什么身份做了什么，而不只是看见一个“已连接”的标签。

## 公开参考

- [Windows 双机协作公开教程](https://github.com/AIPanda0222/windows-remote-collaboration)
- [A1–A8 专网及 SSH 入门](https://github.com/AIPanda0222/windows-remote-collaboration/blob/main/01-muse-ssh.md)
- [Microsoft OpenSSH 安装](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?pivots=windows-11)
- [Microsoft OpenSSH 公钥授权](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)
- [Microsoft OpenSSH Server 配置](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration)
- [Microsoft Windows 防火墙规则](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)
- [Microsoft AccessChk：有效访问权限](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
- [OpenSSH 客户端配置](https://man.openbsd.org/ssh_config)
- [OpenSSH 客户端命令及环境变量](https://man.openbsd.org/ssh)
- [Tailscale 连接类型](https://tailscale.com/docs/reference/connection-types)
