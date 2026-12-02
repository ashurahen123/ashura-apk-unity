# 客户端发布目录（Release）

本目录用于存放 **Ashura APK → Unity** 全平台单文件绿色客户端与完整性校验文件：

| 适用系统 | 文件名 | 说明 |
| :--- | :--- | :--- |
| **Windows 10 / 11 (64 位)** | `ashura-apk-unity-win10-11-x64.exe` | 原生桌面窗口版（缺 WebView2 时自动无感降级） |
| **Windows 7 SP1 / 8 / 10 / 11 (64 位)** | `ashura-apk-unity-win7-x64.exe` | Win7 深度兼容通用版（零 WebView2、零 .NET 依赖） |
| **Linux (64 位)** | `ashura-apk-unity-linux-x64` | Linux 单文件 ELF 版（支持桌面窗口与 `--no-browser` 模式） |
| **完整性校验** | `SHA256SUMS.txt` | 各平台文件 SHA-256 哈希校验值 |

> 客户端文件正在准备中，发布就绪后将第一时间更新至本目录与 GitHub Releases。
