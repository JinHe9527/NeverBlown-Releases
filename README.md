# NeverBlown

**免费的加密货币仓位管理与交易复盘工具，支持 Windows 和 macOS。**

填入入场价、止损价和单笔风险预算，NeverBlown 会算出对应的开仓数量。平仓后，可以把最初的计划、持仓期间的操作和最终盈亏放在一起看。

[免费下载](#免费下载) · [自愿赞助](#自愿赞助)

## 免费下载

| 系统 | 安装包 | 版本说明与校验 |
| --- | --- | --- |
| Windows 64 位 | [下载 EXE](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.7/neverblown-0.1.7-x64-setup.exe) | [v0.1.7 稳定版 · 未签名](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.7) |
| Mac · Apple 芯片（M 系列） | [下载 DMG · arm64](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.7-mac-beta.1/neverblown-0.1.7-mac-arm64.dmg) | [v0.1.7 测试版 · 未公证](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.7-mac-beta.1) |
| Mac · Intel | [下载 DMG · x64](https://github.com/JinHe9527/NeverBlown-Releases/releases/download/v0.1.7-mac-beta.1/neverblown-0.1.7-mac-x64.dmg) | [v0.1.7 测试版 · 未公证](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.7-mac-beta.1) |

从 0.1.4 升级，请先下载上表中对应的安装包。自 0.1.5 起，可在「设置 → 通用 → 桌面更新」里检查新版、下载安装包并自动核对 SHA-256。请在安装前备份本机记录并退出应用。

<details>
<summary>安装与文件校验</summary>

升级前请备份本机记录。下载后将文件的 SHA-256 与对应发布页的校验值比对，不一致时请停止安装。校验值不能替代数字签名。

**Windows**　安装包未签名。在下载目录打开 PowerShell，用以下命令计算文件的 SHA-256。

```powershell
Get-FileHash -LiteralPath .\neverblown-0.1.7-x64-setup.exe -Algorithm SHA256
```

**Mac**　在苹果菜单 →「关于本机」查看芯片。Apple 芯片版为交叉打包，尚未在 Apple 芯片上启动测试。两款测试版仅做了临时签名，未经 Apple Developer ID 签名和公证，macOS 可能阻止启动。请保留系统安全设置，参阅 [Mac 安装与校验说明](https://github.com/JinHe9527/NeverBlown-Releases/releases/tag/v0.1.7-mac-beta.1)。

本仓库用于发布安装包、校验文件、说明和打包验证流程。GitHub 自动生成的 Source code 压缩包不含应用源码。

</details>

## 本地运行与账户安全

- 软件在本机运行，交易记录保存在本机。可以先用模拟模式熟悉操作。实时行情和实盘交易需要联网。
- 支持连接 OKX 和 Binance，具体操作取决于交易所和账户权限。请使用独立的 API 密钥，只授予必要权限，**不要开启提现权限**。
- 请遵守所在地法律和平台规则。风险估算不保证实际止损金额，滑点、手续费和成交情况都可能影响结果。软件不提供投资建议。

## 自愿赞助

如果 NeverBlown 对你有帮助，欢迎通过赞助支持软件的维护和更新。

仅接受 **USDT · TRON（TRC20）**。请先确认所在地规则允许。

`TNdfVxTSBDF6MMqJrvH8DbA1Urd6J2jnvT`

<img src="assets/neverblown-donate-usdt-trc20.svg" width="224" height="224" alt="NeverBlown 自愿赞助二维码，仅限 TRON 网络 USDT">

转账前请与软件内「设置 → 支持项目」的完整地址核对。地址、币种或网络不一致时请勿转账。请勿向任何人提供助记词、私钥或验证码。
