<p align="center">
  <img src="assets/banner.svg" alt="Ashura APK to Unity Banner" width="100%"/>
</p>

<p align="center">
  <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <em>Cross-platform Unity IL2CPP project reconstruction client for Windows 7 / 10 / 11 &amp; Linux — 97.72% STRICT core recompilation (0 stubs), full preservation of runtime libraries (Cinemachine, UniTask, Mirror, DOTween, LeanTween, Newtonsoft.Json), and Dual-RP (URP + Built-in) HLSL shader rebuilding. <a href="README.en.md">Read full English documentation →</a></em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-v9%20Full--Stack%20Edition-38e8ff?style=for-the-badge&labelColor=0b1229" alt="Engine v9"/>
  <img src="https://img.shields.io/badge/Unity-2021%20%7C%202022%20%7C%206000-8b5cf6?style=for-the-badge&labelColor=0b1229" alt="Unity Support"/>
  <img src="https://img.shields.io/badge/IL2CPP-ARM64%20%7C%20x64%20(v27--v39)-34d399?style=for-the-badge&labelColor=0b1229" alt="IL2CPP Support"/>
  <img src="https://img.shields.io/badge/Core%20STRICT-97.72%25%20(0%20Stub)-ec4899?style=for-the-badge&labelColor=0b1229" alt="Core STRICT 97.72%"/>
  <img src="https://img.shields.io/badge/Platforms-Win7%20%7C%20Win10%20%7C%20Win11%20%7C%20Linux-f59e0b?style=for-the-badge&labelColor=0b1229" alt="Win7 Win10 Win11 Linux"/>
</p>

<p align="center">
  <a href="#项目简介">核心能力</a> •
  <a href="#降维对比与常规解包工具的本质差距">能力对比</a> •
  <a href="#核心技术栈与引擎架构亮点">技术栈亮点</a> •
  <a href="#实测基准数据公开透明零空桩">实测成绩单</a> •
  <a href="#极简使用流程">使用流程</a> •
  <a href="#客户端下载与全平台支持">客户端下载</a> •
  <a href="docs/USER_GUIDE.md">详细使用手册</a> •
  <a href="#工具中立与免责声明">免责声明</a>
</p>

---

## 项目简介

**Ashura APK → Unity** 是一款面向 **Unity IL2CPP** 构建产物（`.apk` / `.apks` / `.xapk`）的桌面端深度工程重建与分析工具。  
只需将目标安装包拖入客户端，引擎即会从 `libil2cpp.so` 原生机器码、元数据、资源资产与着色器出发，自动重建为一份 **结构完整、逻辑真实、可离线在 Unity Editor 中直接打开的完整 Unity 工程**。

> **四大硬核工程标准：**
> 1. **零空桩、零假还原**：绝不以 `return default;`、`throw null;` 或删减报错方法体来虚增编译率，所有代码均由原生指令与元数据真实语义还原。
> 2. **核心功能第三方库完整保留**：智能剔除冗余统计/广告/归因类 SDK，同时完整保留并深度还原 `Cinemachine`、`UniTask`、`Mirror`（含 `Components`/`Transports`/`Examples`）、`DOTween`、`LeanTween`、`Newtonsoft.Json`、`SimpleWebTransport`、`kcp2k`、`Telepathy` 等影响工程正常运行的关键运行库。
> 3. **场景、组件与视觉渲染高保真**：Scene、Prefab、Inspector 字段、动画、音频、材质与贴图精确对齐原 GUID；URP + Built-in 双管线 Shader 重构彻底告别“满屏粉红”。
> 4. **100% 离线纯净交付**：导出工程自动清洗多余依赖、云端配置与工具残留，**无需安装额外插件，断网本地秒开**。

---

## 降维对比：与常规解包工具的本质差距

| 对比维度 | 常规 Dummy DLL / 开源解包工具 | **Ashura APK → Unity（v9 引擎）** |
| :--- | :--- | :--- |
| **核心 C# 代码逻辑** | 仅剩空壳方法声明，或充斥海量原生指针乱码 / `Unmanaged` 报错，几乎无法编译 | **97.72% STRICT 严格重编译** / **98.18% 0-Marker** / **0 空桩** / **0 类级结构错**，完整保留复杂分支、循环与状态机 |
| **关键第三方功能库** | 要么直接整库截断导致工程大面积缺脚本，要么产出上千条只读字段/异步/接口报错 | **完整保留并专项深度恢复**：`Cinemachine`、`Newtonsoft.Json`、`UniTask`、`LeanTween`、`DOTween`、`Mirror` 全生态达 **91.42%–94.30% STRICT**，自动重建跨程序集 `[assembly: InternalsVisibleTo]` |
| **Scene / Prefab / Inspector** | 常见大面积 `Missing Script`、序列化数值清零、事件绑定丢失 | 外部资源引用 **99.99%–100%**、MonoBehaviour 绑定 **99.19%–99.91%**、Inspector 字段匹配 **99.97%–100%**、ScriptableObject **100%** |
| **材质与 Shader 渲染** | 裸 `DummyShader` 导致材质全粉红、UI `ScrollRect/Mask` 遮罩失效、TMP 文字模糊 | **URP + Built-in 双管线纯 HLSL 重构**：支持实时投影 `ShadowCaster`、切线空间法线贴图、高光 PBR 近似、UI `Stencil` 遮罩、TMP SDF 抗锯齿描边，残留裸 DummyShader = **0** |
| **导出工程纯净度** | 混杂冗余 SDK 报错、残留外部反编译依赖、联网配置脏乱 | 自动清洗冗余外围 SDK、离线化 `manifest.json`、清空云端绑定，**零工具残留、断网本地即开** |
| **本地运行门槛与系统兼容** | 需手工搭建命令行、脚本与反编译环境，且常受限于单一系统 | **全平台单文件免安装**：完整兼容 **Windows 7 SP1 / Windows 10 / Windows 11 / Linux (x64)**，无需预装 .NET 或复杂环境，拖包 → 实时进度 → 一键下载 ZIP |

---

## 核心技术栈与引擎架构亮点

不同于传统的浅层符号提取或脚本拼接工具，**Ashura v9** 采用**全栈自研编译器中端 + AST 语义重写 + Unity 资产图谱重建**多阶段流水线，兼顾深度逻辑还原、视觉可用性与跨平台极简体验：

| 架构层次 | 核心技术栈与工程能力（高层概览） |
| :--- | :--- |
| **底层二进制与元数据引擎** | 基于现代 `.NET` 高性能托管与原生互操作栈，原生解析 ELF（ARM64）/ PE（x64）指令流与多代际 IL2CPP Metadata（v27–v39），完整覆盖 Unity 2021 / 2022 / 6000 |
| **中端 IR 与静态数据流求解** | 自研剪枝 **SSA（静态单赋值）** 中端表示与多轮不动点类型推导引擎，深度处理 ABI 寄存器调用约定、SIMD / 向量打包、指针与结构体数组循环、泛型布局及异常控制流 |
| **C# AST 重写与 Roslyn 编译闭环** | 多阶段抽象语法树（AST）高层语义重写管线，联动 **Roslyn 编译器语义分析**实现严格保语义的自动验证与精准修复（覆盖异步状态机、集合内联、接口下沉、属性封装与跨程序集友元重建），始终坚持零空桩、零删逻辑 |
| **Unity 资产图谱与双管线 Shader** | 深度序列化图谱解析与原 `.meta` GUID 无损对齐；面向 **URP + Built-in** 双渲染管线自动重建纯 **HLSL** 可渲染着色器（覆盖实时阴影、法线贴图、高光 PBR 近似、UI 遮罩与 SDF 字体渲染） |
| **跨平台零依赖桌面客户端** | Windows 10/11 采用 **WPF + WebView2** 现代极光桌面架构并内置自动降级通道；Windows 7 SP1 与 Linux 64 位采用零外部依赖单文件本地安全回环架构（**HTTP/1.1 + SSE + 随机高熵 Token**），搭配 **DPAPI / AES-256-GCM** 本机凭据加密与 **4MB 流式分片传输** |

---

## 实测基准数据（公开透明 · 零空桩）

以下数据均在 **3 组真实大型 Unity IL2CPP ARM64 测试样本**（覆盖 **Unity 2022.3 LTS** 与最新 **Unity 6000.3**，涵盖未混淆、重度符号混淆与元数据加密场景）上，采用对齐真实 Unity 编译模型的 **全程序集零自遮蔽严格重编译（Roslyn STRICT）** 口径实测获得：

### 1. 核心代码与关键第三方库重编译实测

| 测试基准样本（全量统计） | 方法总数 | 退化/空桩 | 类级错误 | **STRICT 严格重编译** | **0-Marker 严格通过** | **非平凡逻辑 Tier-1** | **Tier-1 可执行语句** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **三样本核心程序集合计**（`Assembly-CSharp` 等） | 44,189 | **0 (0.00%)** | **0** | **97.72%** (`43,182`) | **98.18%** | **95.63%** | **544,281 条** |
| **镜头与序列化库**（`Cinemachine + Newtonsoft.Json`） | 5,247 | **0 (0.00%)** | **1** | **91.42%** (`4,797`) | **93.71%** | **81.80%** | **45,986 条** |
| **异步/动画/联机库**（`UniTask + LeanTween + DOTween + Mirror`） | 5,935 | **0 (0.00%)** | **3** | **94.20%** (`5,591`) | **95.10%** | **91.77%** | **45,132 条** |
| **Mirror 全联机生态**（核心 + Components + Transports + Examples） | 10,679 | **0 (0.00%)** | **1** | **94.30%** (`10,070`) | **95.24%** | **91.83%** | **77,589 条** |

> **关键第三方运行库专项突破亮点（v9 端到端实测）：**
> - **`UniTask`**：完整下沉 C# 8 默认接口实现与混淆嵌套泛型，全工程编译错误下降 **-86.9%**（`812 → 106`）
> - **`LeanTween` & `DOTween`**：拆分尾合并委托构造、恢复静态结构体嵌套写入与首字段解包，错误分别下降 **-76.0%** 与 **-42.8%**
> - **`Cinemachine`**：ECMA-335 尾部终结闭合消除反编译器崩溃 + 宽结构体数组嵌套成员恢复，错误下降 **-41.4%**
> - **`Newtonsoft.Json`**：完整吐出真实 `IAsyncStateMachine.MoveNext()` 异步状态机（新还原 176 个真实异步方法）+ `ConfigureAwait` 内联清理，错误下降 **-36.6%**
> - **`Mirror` 全家桶**：自动重建跨程序集 `[assembly: InternalsVisibleTo]` 并生成 `Properties/AssemblyInfo.cs`，`Mirror.Transports` 错误下降 **-59.9%**、`SimpleWebTransport` **-45.7%**、`Mirror` 核心 **-32.3%**

### 2. 场景、组件与视觉渲染端到端全盘审计

| 工程级实测指标 | 测试包 A（3D · URP） | 测试包 B（2D 联机 · Built-in） |
| :--- | :---: | :---: |
| **场景（`.unity`）外部引用完整度** | **100.00%** (`125 / 125`) | **99.99%** (`6,966 / 6,967`) |
| **预制体（`.prefab`）外部引用完整度** | **100.00%** (`108,304 / 108,304`) | **100.00%** (`18,682 / 18,682`) |
| **MonoBehaviour `m_Script` 绑定率** | **99.82%** (`76,299 / 76,434`) | **99.91%** (`3,284 / 3,287`) |
| **Inspector 序列化字段匹配度** | **100.00%** (`1,161,511 / 1,161,535`) | **99.97%–100.00%** |
| **ScriptableObject 数据资产还原** | **100.00%** (`725 / 725` 字段) | **100.00%** (`3,572 / 3,572` 字段) |
| **材质 `m_Shader` 绑定 / 残留裸 DummyShader** | **100.00%** (`151/151`) / **0 裸 Dummy** | **100.00%** (`77/77`) / **0 裸 Dummy** |
| **Shader 双管线重构（含阴影/法线/高光/Stencil/SDF）** | **38 / 38 零语法异常** | **12 / 12 零语法异常** |
| **跨程序集 `Properties/AssemblyInfo.cs` 重建** | **11 个程序集自动生成** | **15 个程序集自动生成** |
| **工具残留 / 外部反编译注入依赖** | **0** | **0** |

---

## 极简使用流程

<p align="center">
  <img src="assets/pipeline.svg" alt="Ashura 4-Step Pipeline" width="100%"/>
</p>

1. **下载运行**：获取单文件绿色客户端 `ashura-apk-unity.exe`，双击即可启动，无需安装或在本机配置任何反编译/SDK 环境。
2. **拖入安装包**：在客户端中按界面指引完成后，将 `.apk` / `.apks` / `.xapk` 直接拖入窗口，自动执行 4MB 分片上传并实时展示 5 阶段处理进度。
3. **下载离线工程**：任务完成后一键下载纯净 `.zip` 压缩包，解压至本地英文路径目录。
4. **Unity Hub 打开**：查看解压目录内 `ProjectSettings/ProjectVersion.txt` 标注的 Unity 版本，直接通过 Unity Hub 添加工程目录即可离线打开。

> 📘 更多细节操作与 Unity 打开排查指南请查看 **[完整使用手册（docs/USER_GUIDE.md）](docs/USER_GUIDE.md)**。

---

## 客户端下载与全平台支持

> [!TIP]
> **🚀 v9.0.0 正式版全平台客户端已发布！**  
> 点击前往 **[Releases v9.0.0 下载页面](https://github.com/ashurahen123/ashura-apk-unity/releases/tag/v9.0.0)** 获取对应系统的单文件绿色客户端，下载后可对照 [`release/SHA256SUMS.txt`](release/SHA256SUMS.txt) 校验文件完整性。

### 多平台版本矩阵（均免安装、免预装运行库）

| 适用系统 | 客户端下载 | 特点说明 |
| :--- | :--- | :--- |
| **Windows 10 / Windows 11 (64 位)** | [`ashura-apk-unity-win10-11-x64.exe`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-win10-11-x64.exe) | 原生无边框极光桌面窗口；若旧版 Win10 缺少 WebView2 会**自动无缝切换本地独立窗口模式**，零报错开箱即用 |
| **Windows 7 SP1 / 8 / 10 / 11 (64 位通用版)** | [`ashura-apk-unity-win7-x64.exe`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-win7-x64.exe) | **专为 Win7 及精简系统深度兼容**（~32 MB），零 WebView2 依赖、零 .NET 预装需求，自动以独立极光窗口或默认浏览器打开 |
| **Linux (64 位 · Ubuntu / Debian / Arch / Fedora / CentOS / WSL)** | [`ashura-apk-unity-linux-x64`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-linux-x64) | 原生 64 位 ELF 单文件（~38 MB），`chmod +x` 后直接运行；自动拉起桌面窗口，亦支持 `--no-browser` 无头 / SSH 端口转发模式 |
| **SHA-256 哈希校验清单** | [`SHA256SUMS.txt`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/SHA256SUMS.txt) | 校验各平台客户端完整性 |

### 支持输入格式
- `.apk` · `.apks` · `.xapk`（兼容 **Unity 2021 / 2022 / 6000**，IL2CPP Metadata v27–v39，ARM64 / x64）

---

## 工具中立与免责声明

> [!IMPORTANT]
> **工具中立原则 · 使用者责任自负**
> 1. **纯技术工具属性**：本项目仅提供面向 Unity IL2CPP 构建产物的中立技术分析、资产结构解析与工程重建工具，工具本身不包含、不提供、也不指向任何第三方安装包、受版权保护的素材或源码内容。
> 2. **合法使用场景**：本工具设计用于**自有项目源码丢失抢救、历史构建归档核验、兼容性与性能诊断、以及已获合法许可的技术学习与安全研究**。
> 3. **责任完全由使用者承担**：工具本身无倾向性，**使用者如何选择输入文件、在何种场景下使用本工具，以及对导出结果进行的任何后续保存、修改、传播或使用行为，其全部法律责任与风险均由使用者自行承担**，与工具开发及维护者无关。
> 4. **合规要求**：使用本工具前，请务必确认您对所处理的文件拥有合法权利或已获得权利人明确许可，并严格遵守所在国家/地区的法律法规、软件著作权法及第三方许可协议。若不同意上述条款，请勿下载或使用本工具。
