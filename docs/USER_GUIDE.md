# Ashura APK → Unity 用户使用手册与 FAQ

本手册用于说明 **Ashura APK → Unity** 桌面客户端的运行环境、基本操作流程以及在 Unity Editor 中打开重建工程的注意事项。

---

## 一、快速上手（4 步完成）

### 1. 选择对应系统的客户端并启动
从本仓库 `release/` 目录或 GitHub Releases 下载与您系统对应的单文件绿色客户端（**均无需安装、无需本机预装 .NET 或反编译环境**）：

- **Windows 10 / 11 (64 位)**：下载 `ashura-apk-unity-win10-11-x64.exe`，放入独立纯英文目录（如 `D:\AshuraClient\`）双击运行。若较旧 Windows 10 未安装 WebView2，程序会自动以本地独立窗口模式启动，不会报错中断。
- **Windows 7 SP1 / 8 / 10 / 11 通用版**：下载 `ashura-apk-unity-win7-x64.exe`，无需 WebView2、无需 .NET，双击后自动以独立桌面窗口（或系统默认浏览器）打开完整极光界面。
- **Linux (64 位，Ubuntu / Debian / Arch / Fedora / CentOS / WSL)**：下载 `ashura-apk-unity-linux-x64`，赋予执行权限后直接启动：
  ```bash
  chmod +x ./ashura-apk-unity-linux-x64
  ./ashura-apk-unity-linux-x64
  ```
  - 桌面环境会自动拉起独立应用窗口（或系统默认浏览器）；
  - 若在无桌面 Linux 服务器 / SSH 环境使用，可加参数指定固定端口并通过 SSH 本地转发访问：
    ```bash
    ./ashura-apk-unity-linux-x64 --no-browser --port=18765
    ```
- Windows 首次启动若触发 SmartScreen 提示，可先核对发布页提供的 `SHA256SUMS.txt` 哈希值，确认一致后点击 **“更多信息” → “仍要运行”**。

### 2. 登录进入工作台
- 启动客户端后，按客户端界面指引完成登录即可进入主工作台；本地会话凭据通过 Windows **DPAPI** 本机加密保存。

### 3. 拖入安装包并追踪进度
- 支持 `.apk`、`.apks`、`.xapk` 格式，兼容 **Unity 2021 / 2022 / 6000（IL2CPP ARM64 / x64）**。
- 直接将目标文件拖入主窗口上传区域（或点击选择文件），客户端自动采用 **4MB 分片上传**，支持数百 MB 至 1GB+ 大体积文件稳定传输。
- 转换期间可实时查看 5 个处理阶段：
  1. 安全解包与元数据解析
  2. IL2CPP 深度语义反编译（零空桩真实逻辑还原）
  3. Unity 场景 / 预制体 / 资源 / 关键第三方运行库装配
  4. URP + Built-in 双管线 Shader 可渲染重构与离线无权柄清洗
  5. 工程完整性校验与独立 ZIP 打包

### 4. 解压并用 Unity Hub 打开
- 处理完成后下载 `.zip` 压缩包，解压至**无中文、无空格**的本地目录（如 `D:\Projects\RestoredProject`）。
- 打开解压目录中的 `ProjectSettings/ProjectVersion.txt`，确认该工程对应的 Unity 版本（如 `2022.3.x` 或 `6000.3.x`）。
- 在 **Unity Hub** 中点击 **Add（添加）**，选中工程根目录并使用对应（或同大版本最新 LTS）Unity Editor 即可直接离线打开。

---

## 二、在 Unity 中打开工程的建议

1. **断网可开**：导出工程中的 `Packages/manifest.json` 已自动清理多余外部源与遥测模块，`ProjectSettings.asset` 已清除云端项目绑定，离线环境即可正常加载。
2. **编译配置已自动就绪**：
   - `ProjectSettings.asset` 已默认开启 `allowUnsafeCode`。
   - 存在跨程序集 `internal` 互访的模块（如 `Mirror` 与 `Mirror.Components` / `Mirror.Transports` / `Mirror.Examples` 等）已自动生成 `Properties/AssemblyInfo.cs`（`[assembly: InternalsVisibleTo(...)]`），无需手工补全。
3. **关于渲染管线与 Shader**：
   - 导出的 Shader 已自动重构为同时兼容 **URP** 与 **Built-in** 的纯 HLSL 双管线版本，支持实时投影、切线空间法线贴图、高光近似、UI Stencil 遮罩与 TextMeshPro SDF 抗锯齿描边。
   - 若工程原为 URP 管线，请确保 Unity 项目已启用对应版本的 `Universal RP` 包。
4. **关于外围 SDK 与核心功能库**：
   - 外围冗余广告/归因/统计类 SDK 会被自动剥离，以减少工程干扰报错；
   - 决定工程正常逻辑与画面的常用功能库（`Cinemachine`、`DOTween`、`LeanTween`、`UniTask`、`Mirror`、`Newtonsoft.Json` 等）均**完整保留并深度恢复**。

---

## 三、常见问题（FAQ）

### Q1：支持哪些安装包格式与 Unity 版本？
支持 `.apk`、`.apks`、`.xapk`，覆盖 Unity 2021 / 2022 / 6000（IL2CPP Metadata v27–v39，ARM64 与 x64）。

### Q2：为什么部分类名或变量名显示为无意义字母组合？
若原始构建包在编译前经过了符号混淆处理，原始人类可读标识符在原生二进制产物中已物理不存在。引擎会完整保留其真实可执行逻辑，并自动处理混淆嵌套泛型参数对齐与显式接口成员修复。

### Q3：导出工程中是否仍可能存在少量编译提示？
在多组复杂 IL2CPP 样本全量测试中，核心程序集达到 **97.72%** 严格重编译通过（0 空桩、0 类级错误），常用第三方功能库达到 **91.42%–94.30%**。极少数超大型底层指针/密码学/手写异步状态机函数中若残留少量局部类型歧义，按 Unity Console 提示微调即可通过。

### Q4：体积较大的 `.xapk` 上传会失败吗？
客户端内置 **4MB 自动分片传输**，大包上传更稳健；处理耗时取决于脚本与资源体量，一般为 **1–6 分钟**。

### Q5：Windows 7 或未装 WebView2 的旧版 Windows 10、Linux 都能正常用吗？
可以！本工具专门提供跨平台单文件支持：
- **Windows 7 SP1 / Windows 8 / 精简版 Windows 10** 请直接使用 `ashura-apk-unity-win7-x64.exe`，完全不依赖 WebView2 与预装 .NET；
- **Windows 10 / 11** 使用 `ashura-apk-unity-win10-11-x64.exe` 时，若系统未安装 WebView2 也会自动降级到本地窗口模式正常运行；
- **Linux 64 位** 使用 `ashura-apk-unity-linux-x64`，直接 `chmod +x` 即可运行，无桌面环境支持 `--no-browser --port=<端口>`。

---

## 四、工具中立与使用责任说明

本软件为中立技术工具，仅限用于自有工程恢复、版本归档验证与合法许可的技术研究。**具体如何使用本工具、输入何种文件以及由此产生的一切后果，均由使用者自行承担全部法律与合规责任。**
