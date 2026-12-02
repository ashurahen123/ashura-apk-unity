# Ashura APK → Unity 用户使用手册与 FAQ

欢迎使用 **Ashura APK → Unity** 桌面客户端。本手册涵盖从下载启动、上传还原到在 Unity Editor 中顺畅打开工程的完整步骤。

---

## 一、快速开始（4 步完成还原）

### 1. 启动客户端
- 从本仓库 `release/` 目录或 GitHub Releases 下载单文件绿色客户端 `ashura-apk-unity.exe`。
- 建议放在非系统盘的独立英文路径文件夹下（如 `D:\AshuraClient\ashura-apk-unity.exe`），双击即可直接运行，**无需安装**。
- 若 Windows Defender SmartScreen 首次弹窗提示“未知发布者”，点击 **“更多信息” → “仍要运行”** 即可（也可先核对发布页提供的 `SHA256SUMS.txt` 哈希值）。

### 2. 注册登录与试用
- 首次打开请在登录界面注册个人账号，本地登录凭证采用 Windows **DPAPI** 本机加密保存，下次打开自动保持登录。
- **免费试用**：新设备在内测期自动享有免费体验额度，可直接上传真实安装包测试完整还原效果。
- **卡密激活**：试用额度用完后，在客户端“授权/卡密”页面输入获得的授权码即可一键激活。

### 3. 拖入游戏包开始还原
- 支持 `.apk`、`.apks`、`.xapk` 三种格式，支持 **Unity 2021 / 2022 / 6000（IL2CPP ARM64 / x64）**。
- 直接将文件拖入客户端主窗口上传区（或点击选择文件），客户端会自动以 **4MB 分片**稳定上传，支持大体积 `.xapk` 商业手游。
- 转换期间可在界面实时查看 5 阶段云端进度：
  1. 安全解包与元数据提取
  2. IL2CPP 深度反编译（零空桩真实逻辑恢复）
  3. Unity 场景 / 预制体 / 资源 / 玩法第三方库完整装配
  4. URP + Built-in 双管线 Shader 可渲染重构与离线无权柄清洗
  5. 完整工程校验与独立 ZIP 打包

### 4. 下载并打开 Unity 工程
- 任务完成后点击下载获取 `.zip` 压缩包，解压到本地**无中文、无空格**的目录（推荐如 `D:\Projects\MyGame`）。
- 打开解压目录下的 `ProjectSettings/ProjectVersion.txt`，查看原游戏使用的 Unity 版本（例如 `2022.3.62f3` 或 `6000.3.x`）。
- 打开 **Unity Hub** → **Add（添加）** → 选中解压后的工程根目录，选择对应（或同大版本最新 LTS）Unity 版本打开即可。

---

## 二、在 Unity 中打开工程的最佳实践

1. **离线秒开无需联网**：导出的 `Packages/manifest.json` 已自动清理私有源与遥测包，且已关闭云端 `cloudProjectId` 绑定，断网环境也可直接打开。
2. **`allowUnsafeCode` 与友元程序集已自动就绪**：
   - `ProjectSettings.asset` 已默认开启 `allowUnsafeCode`。
   - 跨程序集 `internal` 访问（如 `Mirror` 与 `Mirror.Components` / `Mirror.Transports` / `Mirror.Examples`）已自动生成 `Properties/AssemblyInfo.cs`（`[assembly: InternalsVisibleTo(...)]`），无需手工补写。
3. **关于 Shader 与画面显示**：
   - 所有导出的 Shader 均已自动重构为 **URP + Built-in 双管线纯 HLSL**，支持实时阴影、法线贴图、高光、UI Stencil 遮罩与 TextMeshPro SDF 描边。
   - 若原游戏使用 URP 渲染管线，请确保 Unity 项目已加载对应 URP 包（或直接在 `Package Manager` 确认 `Universal RP` 已启用）。
4. **关于被剥离的第三方商业 SDK**：
   - 为了让工程开箱即可运行，广告（AdMob / IronSource / AppLovin / Unity Ads 等）、归因（AppsFlyer / Adjust）、统计与支付 SDK 已自动剥离；
   - **全部玩法相关第三方库**（`Cinemachine`、`DOTween`、`LeanTween`、`UniTask`、`Mirror`、`Newtonsoft.Json` 等）均**完整保留并深度还原**。

---

## 三、常见问题（FAQ）

### Q1：支持哪些安装包格式与 Unity 版本？
支持 `.apk`、`.apks`、`.xapk`，覆盖 Unity 2021 / 2022 / 6000（IL2CPP Metadata v27–v39，ARM64 与 x64）。

### Q2：为什么有些类名或变量名是乱码字母（如 `GHGGCHGEHGEECJJ`）？
原游戏打包时使用了商业混淆器（如 BeeByte / OPS Obfuscator）将符号名永久抹去。由于原始人类可读名称在二进制文件中已物理不存在，引擎会**100% 忠实还原其可运行的真实逻辑与结构**，并通过混淆泛型参数对齐、显式接口属性修复确保其能正常编译运行。

### Q3：导出工程中会有残余的少量编译报错吗？
在三款真实商业手游全量实测中，核心业务逻辑 **97.72%** 严格重编译通过（0 空桩、0 类级结构错），六大玩法第三方库达 **91.42%–94.30%**。剩余极少数集中在数百行超大型混淆/密码学/手写底层异步状态机方法中的局部类型歧义，只需按 Unity Console 提示做极少量局部微调即可全绿运行。

### Q4：上传很大（几百 MB ~ 1GB+）的 `.xapk` 会中断吗？
客户端内置 **4MB 自动分片上传**，对大文件非常友好；建议保持网络稳定，转换时间视工程脚本与资源规模通常在 **1–6 分钟**左右。

### Q5：打开客户端提示缺少 WebView2 怎么办？
Windows 11 已系统原生自带 WebView2；若在较旧版本 Windows 10 上提示缺失，按弹窗指引安装微软官方 **Microsoft Edge WebView2 Runtime**（约 2MB 引导安装器）即可正常运行。
