# VPS 服务器选购、部署搭建与全链路防泄露实战手册

从零开始购买海外 VPS、初始化服务器、安装 3X-UI 生成节点参数，到 Windows/iOS 双端严谨分流与零泄露验收的完整复刻指南

> **脱敏说明**：本文档已做脱敏处理，原文中的服务器公网 IP、SSH 端口、3X-UI 面板端口与安全路径、面板用户名、节点端口、ShortID 均已替换为占位符，使用时填入你自己的真实信息。**请勿将填好真实信息的版本上传至公开仓库。**

## 全流程闭环总览（从 0 到 1 只需 6 步）

- **第 1 步（选购与开通）**：挑选线路优质的海外 VPS（如美西 CN2 GIA / 9929 / CMIN2 线路），镜像选择 Ubuntu 24.04 LTS，获取公网 IP、SSH 端口与 root 密码。
- **第 2 步（首次连接与初始化）**：通过本地 PowerShell 首次登录服务器，更新系统并开启 BBR 加速，一键安装 3X-UI 面板，记下生成的随机端口与安全路径。
- **第 3 步（建立 SSH 隧道进后台）**：通过 ssh -L 端口转发在本地浏览器打开 3X-UI 后台，新建 VLESS + Reality + Vision 入站节点，生成客户端必需的 UUID、公钥（Public Key）与 ShortID。
- **第 4 步（Windows 端部署）**：在 Clash Verge（Mihomo 内核）导入严谨分流 YAML 配置，开启 TUN 模式，实现海外代理 + 国内软件/网站直连。
- **第 5 步（iOS 端部署）**：在 Shadowrocket 填入同组节点参数，关闭多路复用、开启 UDP 转发，实现双端同步。
- **第 6 步（零泄露验收）**：通过关闭浏览器安全 DNS、禁用 IPv6、拦截 WebRTC，并在无痕窗口用 ip.sb 与 browserleaks.com 完成全链路验收。

## 一、VPS 服务器选购指南与开通操作

### 1.1 选购前必须看懂的 4 个核心指标

购买用于自建代理的海外 VPS，最忌讳只看 CPU 和内存大小而忽略网络线路。决定实际网速和晚高峰卡不卡的核心是“回国线路”与“IP 质量”：

| 选购维度 | 推荐标准 | 避坑与选型说明 |
| --- | --- | --- |
| 机房地域与线路 | 美西（洛杉矶/圣何塞）三网优化线路（CN2 GIA / 联通 9929 / 移动 CMIN2）或日本/新加坡优化线路 | 普通国际线路（163 骨干网）晚高峰丢包极严重；美西优化线路价格适中、解锁海外 AI 服务（Gemini/ChatGPT）最友好 |
| IP 类型与纯净度 | 原生 IP 或双 ISP / 住宅属性 IP（如丽萨主机等主打纯净 IP 的服务商） | 普通机房广播 IP 容易被 Google 频繁弹验证码，或被流媒体/AI 平台限制访问 |
| 硬件配置要求 | 1 核 CPU / 1GB 内存 / 10GB~20GB SSD 硬盘 / 500GB+ 月流量 | 仅跑 3X-UI + Xray 节点非常省资源，1H1G 配置完全绰绰有余，无需多花钱买高配 |
| 操作系统镜像 | Ubuntu 24.04 LTS（其次 Debian 12） | 下单时直接在 OS 选项里选 Ubuntu 24.04；切勿选 Windows 系统（极其卡顿且耗资源） |

### 1.2 下单购买与获取核心凭证的操作步骤

- **1. 注册与下单注意：**注册服务商账号时可使用常用邮箱，填写资料保持真实合理（避免随意乱填明显虚假信息触发风控砍单）；付款时如用代理访问官网，注意部分商家会拦截代理 IP 下单，必要时切回国内直连下单。
- **2. 进入控制台获取 3 项连接凭证：**付款开通后（通常 1~3 分钟内自动创建完成），进入服务商后台的“产品服务 / 实例详情”页面，抄录以下 3 项核心信息：
- **公网 IPv4 地址（IP Address）：**例如 `<你的服务器IP>`，这是你连接服务器和配置节点的唯一门牌号。
- **SSH 端口号（Port）：**常规服务商默认是 22，部分商家为防扫描会分配随机高位端口（如 `<随机高位端口>`），务必看清控制台面板显示。
- **管理员账号与密码：**Linux 默认超级管理员账号为 root，密码在控制台页面点击小眼睛查看或通过邮件发送。

> **刚买完 VPS 怎么测试 IP 干不干净、端口通不通？**
>
> 1. 拿到 IP 后先别急着装软件，打开在线检测工具（如 ping.pe 或 itdog.cn），输入你的服务器 IP，确认国内三网（电信/联通/移动）都能正常 Ping 通，排除开局就买到被墙 IP 的情况。
> 2. 首次用 Windows PowerShell 连接时（ssh root@IP -p 端口），屏幕会弹出 Are you sure you want to continue connecting (yes/no)?，必须完整输入 yes 并回车；随后输入密码时屏幕上是完全不显示任何字符或星号的（Linux 安全机制），直接粘贴或盲打完按回车即可。

## 二、VPS 初始化部署与获取节点必要参数（IP / UUID / 密钥）

### 2.1 首次登录服务器与环境初始化

在本地 Windows 电脑打开 PowerShell（注意提示符为 PS C:\>），使用控制台拿到的凭证首次登录服务器，并执行系统更新与开启 BBR 网络加速：

```bash
# 第 1 步：首次直连登录服务器（把尖括号替换成你的实际信息）
ssh root@<你的服务器IP> -p <SSH端口号>
# 第 2 步：更新 Ubuntu 软件包索引（遇到提示直接回车确认）
apt update -y && apt install -y curl socat
# 第 3 步：开启 Linux 内核自带的 BBR 拥塞控制加速（显著提升跨境传输速度）
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
# 验证 BBR：运行 lsmod | grep bbr，输出包含 tcp_bbr 即开启成功
```

### 2.2 安装 3X-UI 面板并配置安全访问

在服务器命令行中运行 3X-UI 官方一键安装脚本，安装过程中按提示设置面板安全参数。安装脚本地址：3X-UI 官方仓库 mhsanaei/3x-ui 的 install.sh（raw.githubusercontent.com 域名下）。

安装脚本交互提示应对指南：

- 1. 是否自定义账号密码？ -> 输入 y，设置强用户名（如 <你的面板用户名>）和复杂密码
- 2. 是否自定义面板端口？ -> 输入 y，设置一个 10000~60000 之间的高位端口（如 <面板端口>）
- 3. 面板安全路径（Web Base Path）：脚本会自动生成一串随机字符（如 <你的随机安全路径>），务必完整保存！
- 4. 安装完成后，运行以下命令检查运行状态与监听地址：`ss -tulpn | grep x-ui`

> 注：上文的官方一键安装命令原文是一行 curl 下载并用 bash 执行的命令，因工具限制未在此处逐字收录，请从原版文档或 3X-UI 官方仓库 README 中复制。

为了最高级别的安全防护，建议在 3X-UI 面板设置中将“监听 IP”设为 127.0.0.1（仅允许本机回环访问，彻底隐藏公网入口）。之后每次进后台，均在本地 Windows PowerShell 运行 SSH 隧道命令：

```bash
# 在本地 Windows 新开一个 PowerShell 窗口建立加密隧道（保持窗口不关闭）：
ssh -L <面板端口>:127.0.0.1:<面板端口> root@<你的服务器IP> -p <SSH端口号>
# 随后在电脑浏览器访问后台（必须是 http:// 开头）：
http://127.0.0.1:<面板端口>/<你的随机安全路径>/
```

### 2.3 在 3X-UI 后台创建节点并获取必需的 6 项核心凭证

登录 3X-UI 后台后，点击左侧「入站列表」->「添加入站」，按以下规范填写即可自动生成客户端所需的全部参数：

| 后台设置项 | 填写 / 操作方式 | 生成的客户端必要参数（复制保存） |
| --- | --- | --- |
| 备注 / 协议 | 备注随意填；协议选择 vless | 对应客户端协议类型：VLESS |
| 监听 IP / 端口 | 监听 IP 留空（默认 0.0.0.0）；端口填一个常用端口（如 443） | 对应客户端端口（Port）：<节点端口>（若服务器开了防火墙 ufw，记得放行此端口） |
| 用户 -> UUID | 点击输入框右侧的「刷新/生成」按钮自动生成标准 36 位 UUID | 必要条件 1：UUID（身份唯一凭证，严禁泄露） |
| 流控 (Flow) | 下拉选择 xtls-rprx-vision | 对应客户端流控：xtls-rprx-vision |
| 传输 (Network) | 保持默认的 tcp（raw） | 对应 Clash 的 tcp / Shadowrocket 的 none |
| 安全 (Security) | 选择 Reality；uTLS 指纹选 chrome | 开启 Reality 伪装加密层 |
| Dest / SNI 伪装域名 | Dest 填 staticview.microsoft.com:443；SNI 填 staticview.microsoft.com | 必要条件 2：SNI（servername），两端必须完全一致 |
| Reality 密钥对 | 点击页面下方的「Get New Cert / 生成新密钥」按钮 | 必要条件 3：Public Key（公钥，填入客户端；Private Key 私钥留在服务端） |
| ShortIds | 点击生成按钮，复制其中任意一串 8~16 位十六进制字符（如 <你的ShortID>） | 必要条件 4：ShortID（客户端握手验证码，必须与服务端列表之一匹配） |

> **部署与进后台最容易踩的 5 个坑**
>
> - 坑点 A（复制错公钥和私钥）：3X-UI 点击生成密钥后会给出 Private Key（私钥）和 Public Key（公钥）两行。服务端自己留着私钥，填入 Clash 和 Shadowrocket 的必须是 Public Key（公钥），填反了绝对连不上！
> - 坑点 B（服务器防火墙拦截端口）：部分 Ubuntu 镜像默认开启了 ufw 防火墙，建好入站后若客户端完全不通，在服务器运行 `ufw allow <节点端口>/tcp && ufw allow <节点端口>/udp` 放行节点端口即可。
> - 坑点 C（把 Windows 命令输进了服务器窗口）：在已经连上服务器的 root@...:~# 窗口里运行 netstat 或 ssh -L 是无效的，必须在本地新开一个 PS C:\> 窗口运行隧道命令。
> - 坑点 D（浏览器自动补全为 https://）：本地 SSH 隧道走的是明文 HTTP（外层已由 SSH 加密），浏览器地址栏必须确保是 http://127.0.0.1:<面板端口>/... 而不是 https://。
> - 坑点 E（隧道窗口被关闭或断开）：关闭 PowerShell 后隧道立即失效。排障时可在本地运行 `netstat -ano | findstr <面板端口>` 查本地监听，在服务器端运行 `ss -tulpn | grep x-ui` 查面板状态。

## 三、Windows 客户端（Clash Verge）严谨分流配置

### 3.1 TUN 模式与系统代理的抉择

在 Windows 端使用 Clash Verge（Mihomo 内核）时，切忌同时开启“系统代理”和“TUN 模式”，两者同时开启容易引发回环端口冲突。日常使用策略如下：

| 运行模式 | 适用场景 | 优势与局限性 |
| --- | --- | --- |
| 仅开 TUN 模式（主力推荐） | 日常网页浏览、AI 工具、海外音视频、命令行开发 | 在虚拟网卡底层接管全系统 TCP/UDP 流量，彻底堵死浏览器 QUIC、IPv6 与本地 DNS 泄露 |
| 仅开系统代理（备用切换） | 打联机网游、使用游戏加速器（UU/雷神等）、运行公司 VPN 或 Tailscale | 仅接管浏览器等常规应用，不抢占虚拟网卡路由表，与游戏反作弊及组网工具零冲突 |

### 3.2 可直接复用的严谨 YAML 配置文件

在 Clash Verge 左侧「订阅」新建本地配置文件并编辑，全选粘贴以下模板，把第 2 步拿到的服务器 IP、端口、UUID、SNI、Public Key 和 ShortID 填入 proxies 区块即可：

```yaml
mixed-port: 7897
allow-lan: false
mode: rule
log-level: info
ipv6: false # 关键：从内核层彻底禁用 IPv6，防止宽带原生 IPv6 绕过代理泄露
unified-delay: true
tcp-concurrent: true
tun:
enable: true
stack: mixed
auto-route: true
auto-detect-interface: true
strict-route: true # 强制严格路由，防止部分应用绕过虚拟网卡
dns-hijack: # 强制劫持系统内所有 53 端口明文 DNS 请求
- any:53
- tcp://any:53
dns:
enable: true
ipv6: false
listen: 0.0.0.0:1053
enhanced-mode: fake-ip
fake-ip-range: 198.18.0.1/16
respect-rules: true
fake-ip-filter: # 国内域名与系统连通性检测不走 Fake-IP，确保国内软件秒开
- "*.lan"
- "*.local"
- "geosite:private"
- "geosite:cn"
- "localhost.ptlogin2.qq.com"
- "+.msftconnecttest.com"
- "+.msftncsi.com"
- "time.*.com"
- "ntp.*.com"
default-nameserver:
- 223.5.5.5
- 119.29.29.29
proxy-server-nameserver:
- https://doh.pub/dns-query
- https://dns.alidns.com/dns-query
nameserver: # 海外域名 DNS 强制走代理通道解析，杜绝本地 DNS 泄露
- https://1.1.1.1/dns-query#PROXY
- https://8.8.8.8/dns-query#PROXY
nameserver-policy:
"geosite:cn,private":
- https://doh.pub/dns-query
- https://dns.alidns.com/dns-query
proxies:
- name: "US-Reality-Node"
type: vless
server: <你的服务器IP>
port: <节点端口>
uuid: "<你的完整UUID>"
network: tcp
tls: true
udp: true
flow: xtls-rprx-vision
servername: "staticview.microsoft.com"
client-fingerprint: chrome
reality-opts:
public-key: "<你的Reality公钥>"
short-id: "<你的ShortID>"
support-x25519mlkem768: true
proxy-groups:
- name: "PROXY"
type: select
proxies:
- "US-Reality-Node"
rules:
# 1. 局域网与本地回环绝对直连
- GEOSITE,private,DIRECT
- GEOIP,private,DIRECT,no-resolve
# 2. 常见国内软件按进程名强制直连（可按需追加游戏或行业软件.exe 名称）
- PROCESS-NAME,WeChat.exe,DIRECT
- PROCESS-NAME,Weixin.exe,DIRECT
- PROCESS-NAME,QQ.exe,DIRECT
- PROCESS-NAME,BaiduNetdisk.exe,DIRECT
- PROCESS-NAME,Thunder.exe,DIRECT
- PROCESS-NAME,DingTalk.exe,DIRECT
# 3. 国内网站与国内 IP 段直连
- GEOSITE,cn,DIRECT
- GEOIP,CN,DIRECT,no-resolve
# 4. 其余所有海外流量兜底走代理
- MATCH,PROXY
```

> **客户端协议参数与本地游戏冲突避坑指南**
>
> 1. 切勿开启多路复用（Mux）与 TCP 快速打开：xtls-rprx-vision 流控本身负责流量整形，如果在 Clash 或 Shadowrocket 中额外开启多路复用（Mux），会导致握手冲突、断流甚至触发特征异常。
> 2. 联机网游与反作弊兼容性：打外服游戏开 UU/雷神等加速器前，务必先关闭 Clash 的 TUN 模式，否则双重虚拟网卡会导致高丢包或无法连接；部分国服反作弊（如腾讯 ACE、拳头 Vanguard）对虚拟网卡敏感，游戏时建议切回系统代理或关闭代理。
> 3. 国内软件误走代理处理：若发现某款国产小众软件或游戏加载慢，打开 Windows 任务管理器查看其进程名（如 Game.exe），在 YAML 的 rules 区块第 2 部分追加一行 `- PROCESS-NAME,Game.exe,DIRECT` 即可。

## 四、iOS 端（Shadowrocket）配置与核对规范

在 iPhone 上使用 Shadowrocket 连接同一节点时，可以直接在 3X-UI 后台点击节点右侧的「二维码」扫码导入，随后逐项核对以下字段是否与服务端严格对齐：

- **基础连接字段：**类型选择 VLESS；地址填写服务器 IP；端口填写 `<节点端口>`（与 3X-UI 入站一致）；UUID 完整粘贴；加密保持“可选择的”。
- **流控与传输层：**流控必须选择 xtls-rprx-vision；传输方式保持 none（对应原始 TCP）；开启 TLS，并点进 TLS 细项核对 SNI（伪装域名）、公钥（Public Key）与 ShortID 是否完整无误。
- **高级开关控制：**“UDP 转发”保持开启（确保语音、视频与 QUIC 流量走代理）；“多路复用”与“TCP 快速开启”必须保持关闭。
- **防 DNS 泄露设置：**在 Shadowrocket 的“配置/设定”中启用加密/远程 DNS 解析，确保海外域名交由代理侧解析，同时使用支持国内直连的分流规则集（如连通性配置）。

## 五、全链路防泄露排查与双端验收标准

很多时候代理软件显示“已连接”，但实际浏览海外网站时仍暴露了真实国内 IP 或宽带运营商 DNS。每次部署或修改配置后，必须按以下 4 项逐一验收：

| 泄露类型 | 成因剖析 | 彻底封堵操作 | 验收方法与合格标准 |
| --- | --- | --- | --- |
| DNS 泄露 | 浏览器开启了“安全 DNS (DoH)”绕过系统，或代理未劫持 53 端口 | 1. 关闭 Chrome/Edge 设置中的“使用安全 DNS”<br>2. 启用 Clash TUN + dns-hijack | 无痕窗口访问 browserleaks.com/dns，下方 DNS 列表全为海外服务器，无国内运营商 |
| IPv6 泄露 | 国内宽带分配了公网 IPv6 地址，而代理仅接管了 IPv4 流量 | 1. Clash 配置设置 ipv6: false<br>2. Windows 网卡属性中取消勾选 TCP/IPv6 | 访问 browserleaks.com/dns 或 ip.sb，页面不显示 240e/2409 开头的国内 IPv6 地址 |
| WebRTC 泄露 | 浏览器进行音视频 STUN 探测时直接走 UDP 暴露真实公网/局域网 IP | 1. 保持 TUN 模式 + 节点开启 UDP 转发<br>2. 浏览器安装 WebRTC Leak Prevent 插件并选 Disable non-proxied UDP | 访问 browserleaks.com/webrtc，Public IP 仅显示节点 IP 或 n/a，无本地真实 IP |
| 分流准确性 | 规则顺序错误导致国内网站绕路美国，或海外网站直连失败 | 确保 rules 中 private 与 cn 规则在 MATCH,PROXY 之前 | 百度搜“IP”显示国内本地 IP；无痕窗口打开 ip.sb 显示美国节点 IP |

> **测试验证时的浏览器缓存与窗口陷阱**
>
> 1. 必须使用无痕/私密窗口复测：浏览器会强缓存 DNS 记录和 HTTP/3 (QUIC) 连接。修改完 Clash 配置或关闭浏览器安全 DNS 后，必须彻底关闭所有浏览器窗口，再按 Ctrl + Shift + N 打开新无痕窗口测试。
> 2. 别用国内网站测代理 IP：在规则模式下，访问百度或 ip138 显示国内 IP 恰恰说明“国内直连分流生效了”，验证代理出口必须访问 ip.sb、ipleak.net 或 browserleaks.com。

## 六、进阶认知：协议演进与云厂商风控底线

### 6.1 协议选型理性评估：“三层铠甲” vs 现役架构

社区近期流行的“三层铠甲”（VLESS Encryption 内层加密 + XTLS Vision + XHTTP + Reality）在理论抗封锁上更激进，但在实际生产使用中需权衡兼容性与复杂度：

- **现役方案已足够稳妥：**VLESS + TCP + Reality + Vision 握手直接、CPU 与延迟开销低，且 Windows（Mihomo）与 iOS（Shadowrocket）支持极为成熟。只要当前节点在本地宽带下稳定不断流，无需盲目追新替换主力。
- **测试隔离原则：**若未来确实遇到阻断需要测试 XHTTP 或内层加密，务必在 3X-UI 中新建一个独立端口的测试入站，先验证 Windows 和 iPhone 双端内核均能正常解析且延迟达标后，再考虑切换。

### 6.2 VPS 合规与安全风控底线（防 Abuse 封机）

各大海外 VPS 服务商持续对数据中心内的开放代理与恶意流量进行主动监测。为避免服务器被暂停或触发合规投诉，必须守住以下底线：

- **杜绝无鉴权端口与开放代理：**所有入站节点必须绑定强随机 UUID 身份验证，严禁搭建无密码认证的 HTTP/SOCKS5 代理，防止被外部僵尸网络当作跳板利用。
- **慎用 Cloudflare 伪装回落：**避免使用伪造 TLS SNI 握手机制并把未认证流量回落至 Cloudflare 基础设施的畸形配置，此类流量特征极易触发机房风控系统的自动封禁。
- **面板与密钥零泄露：**切勿将包含 UUID 和 Reality 公钥的订阅链接公开发布或上传至公开代码仓库；3X-UI 后台始终保持仅监听 127.0.0.1。
