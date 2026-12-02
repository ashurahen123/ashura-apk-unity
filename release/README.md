# 客户端发布目录（Release）

**v9.0.0 全平台单文件绿色客户端已正式发布**，请直接点击下表链接下载，或访问 **[GitHub Releases v9.0.0](https://github.com/ashurahen123/ashura-apk-unity/releases/tag/v9.0.0)**：

| 适用系统 | 直接下载 | 说明 |
| :--- | :--- | :--- |
| **Windows 10 / 11 (64 位)** | [`ashura-apk-unity-win10-11-x64.exe`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-win10-11-x64.exe) | 原生桌面窗口版（缺 WebView2 时自动无感降级） |
| **Windows 7 SP1 / 8 / 10 / 11 (64 位)** | [`ashura-apk-unity-win7-x64.exe`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-win7-x64.exe) | Win7 深度兼容通用版（零 WebView2、零 .NET 依赖） |
| **Linux (64 位)** | [`ashura-apk-unity-linux-x64`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-linux-x64) | Linux 单文件 ELF 版（支持桌面窗口与 `--no-browser` 模式） |
| **完整性校验** | [`SHA256SUMS.txt`](SHA256SUMS.txt) | 各平台文件 SHA-256 哈希校验值 |

> 下载后可在 PowerShell 中运行 `Get-FileHash <文件名> -Algorithm SHA256`（或在 Linux 下运行 `sha256sum <文件名>`）与 `SHA256SUMS.txt` 核对一致。
