# NeverBlown

**Windows 和 macOS 桌面版 · 免费下载，免费使用**

NeverBlown 把交易前的风险预算、持仓中的操作记录和平仓后的复盘放在同一台电脑上。可以先用本地模拟熟悉流程。软件提供自愿赞助入口，是否赞助不影响功能使用。

[支持项目 · 自愿赞助](#自愿赞助)

## 选择适合你的版本

| 系统 | 免费下载 | 说明与校验 |
| --- | --- | --- |
| Windows 64 位 | [下载安装包 · v0.1.4](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.4/neverblown-0.1.4-x64-setup.exe) | [稳定版 · 未签名](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4) |
| Mac · Apple 芯片（M 系列） | [下载 arm64 磁盘映像](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.4-mac-beta.1/neverblown-0.1.4-mac-arm64.dmg) | [测试版 · 未公证](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4-mac-beta.1) |
| Mac · Intel 处理器 | [下载 x64 磁盘映像](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.4-mac-beta.1/neverblown-0.1.4-mac-x64.dmg) | [测试版 · 未公证](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4-mac-beta.1) |

**Mac 用户请注意**　点  →「关于本机」查看芯片。两款 Mac 安装包均为 v0.1.4 测试版，仅做临时签名，没有 Apple Developer ID 签名或 Apple 公证，macOS 可能阻止启动。请先阅读[安装与校验说明](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4-mac-beta.1)，保留系统安全设置。

本仓库提供桌面安装包、校验文件、说明和打包验证流程。GitHub 自动生成的 Source code 压缩包不含软件源码。软件本身免费，使用第三方平台时可能另有费用。

## Windows 安装与校验

1. 升级前备份本机记录。下载后先核对发布者为 `JinHe9527/NeverBlown-Releases`，并确认版本和文件名。
2. v0.1.4 的安装包未使用 Windows 代码签名证书。在下载目录打开 PowerShell，运行下方命令。其他版本请替换为对应的安装包文件名。
3. 比较输出的 SHA-256 与同一版本发布页和校验文件里的值。校验值不同请停止安装。校验只能核对文件是否一致，不能替代数字签名或安全检查。

```powershell
Get-FileHash -LiteralPath .\neverblown-0.1.4-x64-setup.exe -Algorithm SHA256
```

## 使用范围

- **开仓前**，记录入场条件、止损和计划承担的风险金额。
- **持仓中**，核对仓位变化和当前止损下的估算风险。实际结果可能受到滑点、费用及成交情况影响。
- **平仓后**，结合净盈亏、初始风险和操作记录复盘，检查执行与原计划的差距。

交易记录和本地服务保留在本机。实时行情与实盘交易需要联网。连接交易所时请使用独立的 API 凭证，仅授予必要权限，不开启提现权限。请勿公开密钥、账户信息或未经处理的交易日志。

软件支持模拟和实盘操作。仅在所在地法律及相应平台规则允许的范围内使用。软件不提供投资建议，不保证成交、止损结果或盈利。

---

## 自愿赞助

我做 NeverBlown，最想留住的是开仓前写下的风险预算。等交易结束，把它和实际结果放在一起，才知道哪一步偏离了计划。

**NeverBlown 免费下载、免费使用。** 如果它让你少漏记了一笔交易，或帮你找到了反复犯的一个错误，欢迎给仓库点一颗 Star。你也可以自愿赞助，支持我继续修复问题、测试 Windows 和 Mac 版本、完善复盘功能。

赞助不解锁额外功能，也不提供交易信号、投资建议或收益承诺。请先确认所在地规则允许。只使用下面列出的资产和网络。

| 项目 | 内容 |
| --- | --- |
| 资产 | USDT |
| 网络 | TRON（TRC20） |
| 收款地址 | `TNdfVxTSBDF6MMqJrvH8DbA1Urd6J2jnvT` |

<img src="assets/neverblown-donate-usdt-trc20.svg" width="224" height="224" alt="NeverBlown 自愿赞助二维码，仅限 TRON 网络 USDT">

请在转账前把完整地址与软件内「设置 → 支持项目」逐字核对。如有差异，请停止操作。请勿使用其他网络或币种。NeverBlown 不会索要助记词、私钥、验证码或交易所 API 密钥。
