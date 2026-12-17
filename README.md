# Manta for Windows · sing-box 与 Mihomo 双内核代理客户端

**Manta** 把订阅管理、节点测速、规则分流和实时连接监控放在同一个 Windows 客户端里。你可以让日常浏览自动选择低延迟节点，为 AI 服务和流媒体分别指定线路，同时保持局域网设备直连。

**[下载 Windows 最新版](https://github.com/skylink9119/Manta-Windows-Releases/releases/latest)** · [查看历史版本](https://github.com/skylink9119/Manta-Windows-Releases/releases) · [SKYBYTE 博客](https://sky9119.cc/) · [YouTube 频道](https://www.youtube.com/@SKYBYTE9119)

Manta is a Windows proxy client for x64 and ARM64. Switch between sing-box and Mihomo, route traffic by domain or process, and inspect active connections.

## Windows 下载与安装

在 Windows「设置 → 系统 → 关于」中查看系统类型，然后从[最新版本的 Assets 列表](https://github.com/skylink9119/Manta-Windows-Releases/releases/latest)选择一个文件。

| 设备 | 安装版 | 便携版 |
| --- | --- | --- |
| Intel / AMD 64 位电脑 | 文件名以 `x64-setup.exe` 结尾 | [下载 x64 ZIP](https://github.com/skylink9119/Manta-Windows-Releases/releases/latest/download/Manta-Windows-x64-Portable.zip) |
| Windows on ARM | 文件名以 `arm64-setup.exe` 结尾 | [下载 ARM64 ZIP](https://github.com/skylink9119/Manta-Windows-Releases/releases/latest/download/Manta-Windows-arm64-Portable.zip) |

日常使用可选安装版。想先试用可选便携版，完整解压后运行 `Manta.exe`。请保留同目录下的 `cores` 和 `rulesets` 文件夹。GitHub 自动生成的 Source code 归档只包含发布仓库文件。

## 第一次使用

1. 打开「节点 → 导入订阅 / 链接」，粘贴自己的订阅 URL、节点分享链接或配置内容。
2. 点击「一键测速」，手动选定节点，或使用「自动选择」按延迟优选。延迟测试反映响应时间，评估下载速度还要看实际吞吐。
3. 回到「概览」，选择代理内核，将分流模式设为「规则」，启动连接。浏览器等应用通常可以先用 Windows 系统代理。
4. 打开一个网站，再到「分流与监控 → 实时连接」搜索域名，查看它匹配的规则和实际使用的线路。

## sing-box 和 Mihomo 有什么区别？

Manta 在两套内核之间共用订阅、节点和自定义规则。你只需维护一份配置，切换内核时由客户端生成对应的运行配置。每次启用一个内核，切换已连接的内核会重新建立连接。

| 选择 | 什么时候用 | 随包规则 |
| --- | --- | --- |
| **sing-box** | 希望细分不同网站和服务的流量，例如为 AI 和视频各指定一条线路 | 使用 `.srs` 规则集，覆盖国内域名与 IP、AI、流媒体、Telegram、广告等 |
| **Mihomo** | 已有 Clash / Mihomo YAML 订阅，希望按策略组管理节点 | 使用 `.mrs` 规则集处理国内、Apple 和局域网流量，其他场景结合域名和 IP 规则 |

v2.0.1 内置 sing-box 1.14.8、Mihomo 1.19.34 和 16 份离线规则集。两套内核的匹配范围和协议选项存在差异。遇到某个站点线路不符合预期时，可以保持节点不变，切换内核再比较命中规则。

在「设置 → 代理内核」可分别检查内核更新。更新后若出现兼容性问题，可以恢复随应用提供的内置版本。

## 如何同时设置 AI、流媒体和国内直连？

假设你希望浏览网页时自动选择节点，用 ChatGPT 时固定出口，看视频时使用另一条线路。先在「概览」选择**规则模式**，再打开「分流与监控 → 分流规则」。

| 流量 | 建议设置 | 这样设置的好处 |
| --- | --- | --- |
| 日常网页 | 主代理选择「自动选择」 | 由内核按延迟选择可用节点 |
| ChatGPT、Claude、Gemini | 开启「AI 服务」，指定节点 A | 日常浏览更换节点时，AI 服务仍使用指定出口 |
| YouTube、Netflix、Disney+ | 开启「流媒体」，指定节点 B 或自定义组 | 可以为视频单独选择更适合持续传输的线路 |
| 国内网站和 Apple 服务 | 按需开启「国内直连」与「Apple 直连」 | 匹配的请求直接访问，减少代理流量 |
| NAS、打印机、路由器 | 开启「局域网直连」 | 本地设备之间的连接留在内网 |

另有 **Telegram** 和**广告拦截**预设，可分别让匹配的 Telegram 流量走代理、拒绝命中的广告请求。分流只决定请求走哪条线路，服务是否可用还取决于节点、账户和服务端策略。

### 如何为单个网站或程序添加例外？

例如，团队的内部站点都在 `corp.example.com` 下，你希望它们始终直连。点击「新建规则」，选择「域名后缀」，填入 `corp.example.com`，将动作设为直连。下次访问 `git.corp.example.com` 时，就可以在实时连接中检查匹配结果。

- 支持完整域名、域名后缀、域名关键词、IPv4 / IPv6 网段和进程名。动作可选直连、代理或拒绝。
- 在规则模式下，手动规则先于导入的订阅规则和内置场景预设。导入 YAML 时可选择是否采用其中受支持的规则。
- 若不知道应用访问了哪些域名，可以在「实时连接」按进程筛选，再点击「建规则」。修改后请重新发起连接验证。

## 系统代理、TUN 和分流模式怎么选？

**系统代理和 TUN 决定哪些流量进入内核，规则、全局和直连决定进入内核后的流量往哪里走。** 如果浏览器能用而某个程序没有出现在连接列表里，先检查它是否使用了系统代理。

| 使用场景 | 建议 |
| --- | --- |
| 浏览器和遵循 Windows 代理设置的应用 | 使用系统代理。Manta 记录接管前的配置，断开时尝试恢复 |
| 只想让某个终端走代理 | 从设置中复制 PowerShell、CMD 或 Git Bash / WSL 的代理环境变量，在相应终端执行 |
| 应用忽略系统代理，或需要处理 UDP 流量 | 以管理员身份重启并尝试 TUN 模式。实际接管范围取决于系统路由、网卡和应用行为 |

日常按网站分配线路用「规则」。排查故障时，可临时切换「全局」和「直连」，对比同一请求的结果，再切回「规则」。

## 订阅、监控与备份

- **订阅与节点**　支持 Clash / Mihomo YAML、sing-box JSON、Base64 和 SIP008。可解析 VLESS、VMess、Trojan、Shadowsocks、Hysteria2、TUIC、AnyTLS、WireGuard、SOCKS5 和 HTTP 等分享链接。导入时会提取支持的配置项，原文件中的高级指令不一定能完整迁移。
- **流量与连接**　概览显示实时上行、下行速率和本次累计流量。实时连接可按域名、IP、进程、规则和链路筛选，便于找到占用带宽的程序或排查分流问题。
- **网络诊断**　查看出口 IP、归属地、DNS 配置和常用服务的可达性。支持分别配置直连 DNS 与代理 DNS，可在 TUN 模式启用 FakeIP。
- **备份与恢复**　设置中可导出 Manta JSON 备份，也可恢复兼容的 Mac 和 iPhone 备份。恢复前先保存本机配置。备份可能含有明文订阅地址、密码和密钥，请勿公开上传。

## 更新与文件校验

从 v2.0.0 测试版升级时，请先备份、退出应用，再手动安装 [v2.0.1](https://github.com/skylink9119/Manta-Windows-Releases/releases/tag/v2.0.1) 或更新的正式版。之后可以在「设置 → 软件更新」手动检查，或开启启动时自动检查。

v2.0.1 安装包尚未进行代码签名。手动下载时，请从**同一版本**获取 `SHA256SUMS.txt`，在下载目录打开 PowerShell，核对文件名对应的 SHA-256。以下命令以 x64 便携版为例。

```powershell
Get-FileHash .\Manta-Windows-x64-Portable.zip -Algorithm SHA256
```
