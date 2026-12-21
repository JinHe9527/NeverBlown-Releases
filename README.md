# NeverBlown

**免费的加密货币仓位管理与交易复盘工具，支持 Windows 和 macOS。**

填入入场价、止损价和单笔风险预算，NeverBlown 会算出对应的开仓数量。平仓后，可以把最初的计划、持仓期间的操作和最终盈亏放在一起看。

[免费下载](#免费下载) · [功能介绍](#功能介绍) · [自愿赞助](#自愿赞助)

## 免费下载

| 系统 | 安装包 | 版本说明与校验 |
| --- | --- | --- |
| Windows 64 位 | [下载 EXE](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.4/neverblown-0.1.4-x64-setup.exe) | [v0.1.4 稳定版 · 未签名](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4) |
| Mac · Apple 芯片（M 系列） | [下载 DMG · arm64](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.4-mac-beta.1/neverblown-0.1.4-mac-arm64.dmg) | [v0.1.4 测试版 · 未公证](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4-mac-beta.1) |
| Mac · Intel | [下载 DMG · x64](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.4-mac-beta.1/neverblown-0.1.4-mac-x64.dmg) | [v0.1.4 测试版 · 未公证](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4-mac-beta.1) |

<details>
<summary>安装与文件校验</summary>

升级前请备份本机记录。下载后将文件的 SHA-256 与对应发布页的校验值比对，不一致时请停止安装。校验值不能替代数字签名。

**Windows**　安装包未签名。在下载目录打开 PowerShell，用以下命令计算文件的 SHA-256。

```powershell
Get-FileHash -LiteralPath .\neverblown-0.1.4-x64-setup.exe -Algorithm SHA256
```

**Mac**　在苹果菜单 →「关于本机」查看芯片。两款测试版仅做了临时签名，未经 Apple Developer ID 签名和公证，macOS 可能阻止启动。请保留系统安全设置，参阅 [Mac 安装与校验说明](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.4-mac-beta.1)。

本仓库用于发布安装包、校验文件、说明和打包验证流程。GitHub 自动生成的 Source code 压缩包不含应用源码。

</details>

## 功能介绍

| 使用场景 | 可以做什么 |
| --- | --- |
| 开仓前 | 设定单笔风险预算，按入场价和止损价计算仓位，查看预计亏损、保证金占用和计划盈亏比。 |
| 持仓中 | 查看持仓、订单和浮动盈亏。调整止损时，对比修改前后的预计盈亏。如果风险扩大，软件会在确认前提示。 |
| 平仓后 | 对照开仓计划、加减仓记录和实际净盈亏，标记偏离计划的操作，写下原因。 |
| 多笔统计 | 查看胜率、平均盈亏比、最大回撤和盈亏日历，按交易品种和时段查看表现。 |

### 计划亏损 50 USDT，为什么最后亏了 75？

假设一笔模拟交易的初始风险是 **50 USDT**，也就是 **1R**。持仓期间放宽了止损，预计亏损变成 70 USDT。平仓时，滑点和手续费又多花了 5 USDT。

最后净亏 **75 USDT（−1.5R）**。把止损修改记录和成交明细放在一起看，就能分清多亏的 25 USDT 里，20 来自放宽止损，5 来自成交成本。

### 本地运行与账户安全

- 软件在本机运行，交易记录保存在本机。可以先用模拟模式熟悉操作。实时行情和实盘交易需要联网。
- 支持连接 OKX 和 Binance，具体操作取决于交易所和账户权限。请使用独立的 API 密钥，只授予必要权限，**不要开启提现权限**。
- 请遵守所在地法律和平台规则。风险估算不保证实际止损金额，滑点、手续费和成交情况都可能影响结果。软件不提供投资建议。

## 自愿赞助

**NeverBlown 的所有功能都可以免费使用。**

如果你想支持后续开发，可以在这里赞助。赞助款主要用于日常维护和新版本测试。

仅接受 **USDT · TRON（TRC20）**。请先确认所在地规则允许。

`TNdfVxTSBDF6MMqJrvH8DbA1Urd6J2jnvT`

<img src="assets/neverblown-donate-usdt-trc20.svg" width="224" height="224" alt="NeverBlown 自愿赞助二维码，仅限 TRON 网络 USDT">

转账前请与软件内「设置 → 支持项目」的完整地址核对。地址、币种或网络不一致时请勿转账。请勿向任何人提供助记词、私钥或验证码。
