# 客户端发布目录（Release）

本目录用于存放正式版 **Ashura APK → Unity** Windows 单文件绿色客户端及哈希校验文件：

- `ashura-apk-unity.exe` — Windows 10/11 64 位单文件免安装客户端（*待正式公网服务端地址配置完成后发布*）
- `SHA256SUMS.txt` — 客户端文件 SHA-256 完整性校验值

---

## 仓库维护者发布备忘

待正式公网服务端域名 / IP 配置完成后：

1. 在研发仓库更新 `ServerConfig.BaseUrl` 并发布单文件 `ashura-apk-unity.exe`。
2. 生成校验值并同步发布到本仓库与 GitHub Releases：

```powershell
# 计算 SHA-256
Get-FileHash .\ashura-apk-unity.exe -Algorithm SHA256 | Format-List

# 方式 A：通过 GitHub Releases 发布（推荐，下载更快且不膨胀 Git 历史）
gh release create v9.0.0 .\ashura-apk-unity.exe .\SHA256SUMS.txt `
  --repo ashurahen123/ashura-apk-unity `
  --title "Ashura APK → Unity v9.0.0" `
  --notes "正式版单文件客户端（内置 v9 玩法第三方库与全栈深度还原引擎）"

# 方式 B：如需同时放入本目录，直接拷贝后 git add / commit / push（文件约 65MB < GitHub 100MB 上限）
```
