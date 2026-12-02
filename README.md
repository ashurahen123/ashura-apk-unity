<p align="center">
  <img src="assets/banner.svg" alt="Ashura APK to Unity Banner" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-v9%20Gameplay%20Edition-38e8ff?style=for-the-badge&labelColor=0b1229" alt="Engine v9"/>
  <img src="https://img.shields.io/badge/Unity-2021%20%7C%202022%20%7C%206000-8b5cf6?style=for-the-badge&labelColor=0b1229" alt="Unity Support"/>
  <img src="https://img.shields.io/badge/IL2CPP-ARM64%20%7C%20x64%20(v27--v39)-34d399?style=for-the-badge&labelColor=0b1229" alt="IL2CPP Support"/>
  <img src="https://img.shields.io/badge/Core%20STRICT-97.72%25%20(0%20Stub)-ec4899?style=for-the-badge&labelColor=0b1229" alt="Core STRICT 97.72%"/>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20单文件免安装-f59e0b?style=for-the-badge&labelColor=0b1229" alt="Windows 10/11"/>
</p>

<p align="center">
  <a href="#为什么选择-ashura">核心优势</a> •
  <a href="#降维对比与传统解包工具的本质差距">实力对比</a> •
  <a href="#真实商业手游实测数据公开透明零空桩">实测成绩单</a> •
  <a href="#极简上手流程">使用流程</a> •
  <a href="#客户端下载">客户端下载</a> •
  <a href="docs/USER_GUIDE.md">完整使用手册</a>
</p>

---

## 为什么选择 Ashura？

**Ashura APK → Unity** 是一套面向商业 **Unity IL2CPP** 游戏打造的全栈深度工程还原客户端。  
你只需要把 `.apk` / `.apks` / `.xapk` 拖进客户端，云端引擎便会从底层 `libil2cpp.so` 原生机器码、元数据、资源包与着色器出发，直接交付一份 **完整、干净、可离线用 Unity Hub 打开的真实 Unity 工程**。

> **我们严守四条硬核底线：**
> 1. **零空桩造假**：绝不用 `return default;`、`throw null;` 或删除方法体来充数，每一行都是从原生机器码还原出的真实逻辑。
> 2. **玩法第三方库绝不截断**：仅智能剥离广告、归因、支付、遥测 SDK；对 `Cinemachine`、`UniTask`、`Mirror`（含 `Components`/`Transports`/`Examples`）、`DOTween`、`LeanTween`、`Newtonsoft.Json`、`SimpleWebTransport`、`kcp2k`、`Telepathy` 等决定游戏画面、手感与联机流程的玩法库**完整保留并深度还原**。
> 3. **所见即所得的渲染与场景**：场景层级、预制体、Inspector 数值、动画、音频、材质与 Shader 完整对齐原 GUID；双管线 Shader 重构彻底告别“满屏粉红”。
> 4. **100% 离线纯净交付**：导出工程自动清洗云端绑定、多余依赖与工具残留，**无需安装任何插件，断网本地秒开**。

---

## 降维对比：与传统解包工具的本质差距

| 对比维度 | 传统 Dummy DLL / 开源解包器 | **Ashura APK → Unity（v9 引擎）** |
| :--- | :--- | :--- |
| **核心 C# 业务逻辑** | 只有空壳方法头，或充斥海量指针乱码 / `Unmanaged` 报错，根本无法编译 | **97.72% STRICT 严格重编译** / **98.18% 0-Marker** / **0 空桩** / **0 类级结构错误**，完整保留真实玩法与复杂状态机 |
| **玩法相关第三方库** | 要么一刀切全部删掉导致工程缺组件，要么反编译出上千条只读字段/异步/接口报错 | **全部完整保留并专项深度修复**：`Cinemachine`、`Newtonsoft.Json`、`UniTask`、`LeanTween`、`DOTween`、`Mirror` 全生态达 **91.42%–94.30% STRICT**，自动重建跨程序集 `[assembly: InternalsVisibleTo]` |
| **Scene / Prefab / Inspector** | 经常出现大面积 `Missing Script`、字段值归零、事件回调断裂 | 外部资源引用 **99.99%–100%**、MonoBehaviour 绑定 **99.19%–99.91%**、Inspector 字段匹配 **99.97%–100%**、ScriptableObject **100%** |
| **材质与 Shader 显示** | 导出裸 `DummyShader` 导致场景一片粉红、UI `ScrollRect/Mask` 遮罩溢出、TMP 文字糊成一团 | **URP + Built-in 双管线纯 HLSL 重构**：自带实时阴影 `ShadowCaster`、法线贴图、高光 PBR 近似、UI `Stencil` 遮罩、TMP SDF 抗锯齿描边，残留裸 DummyShader = **0** |
| **导出工程洁净度** | 混杂广告 SDK 报错、残留反编译依赖、联网报错、配置脏乱 | 自动剥离广告/归因/支付 SDK，离线化 `manifest.json`，脱敏 `ProjectSettings`，**零工具残留、断网即开** |
| **本地环境要求** | 需要手工配置命令行、脚本、工具链与反编译依赖 | **Windows 单文件 `.exe` 绿色免安装**，无边框极光流体 UI，拖包上传 → 实时进度 → 一键下载 ZIP |

---

## 真实商业手游实测数据（公开透明 · 零空桩）

以下数据全部来自 **3 款真实上线商业 Android ARM64 手游**（覆盖 **Unity 2022.3 LTS** 与最新 **Unity 6000.3**，涵盖未混淆、重度混淆与元数据加密样本），采用对齐真实 Unity 编译模型的 **全程序集零自遮蔽严格重编译（Roslyn STRICT）** 口径实测：

### 1. 核心业务代码与玩法第三方库编译还原实测

| 实测对象（真实商业手游） | 方法总数 | 退化/空桩 | 类级错误 | **STRICT 严格重编译** | **0-Marker 严格通过** | **纯业务逻辑 Tier-1** | **Tier-1 可执行语句** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **三游戏核心业务合计**（`Assembly-CSharp` 等） | 44,189 | **0 (0.00%)** | **0** | **97.72%** (`43,182`) | **98.18%** | **95.63%** | **544,281 条** |
| **镜头与存档库**（`Cinemachine + Newtonsoft.Json`） | 5,247 | **0 (0.00%)** | **1** | **91.42%** (`4,797`) | **93.71%** | **81.80%** | **45,986 条** |
| **动画/异步/联机库**（`UniTask + LeanTween + DOTween + Mirror`） | 5,935 | **0 (0.00%)** | **3** | **94.20%** (`5,591`) | **95.10%** | **91.77%** | **45,132 条** |
| **Mirror 全联机生态**（核心 + Components + Transports + Examples） | 10,679 | **0 (0.00%)** | **1** | **94.30%** (`10,070`) | **95.24%** | **91.83%** | **77,589 条** |

> **关键玩法库专项能力亮点（v9 实机全工程校验）：**
> - **`UniTask`**：完整下沉 C# 8 默认接口实现与混淆嵌套泛型，实机全工程编译报错狂降 **-86.9%**（`812 → 106`）
> - **`LeanTween` & `DOTween`**：拆分尾合并委托构造、恢复静态结构体嵌套写回与首字段解包，报错分别下降 **-76.0%** 与 **-42.8%**
> - **`Cinemachine`**：ECMA-335 尾部闭合修复反编译器崩溃 + 宽结构体数组嵌套成员恢复，报错下降 **-41.4%**
> - **`Newtonsoft.Json`**：完整吐出真实 `IAsyncStateMachine.MoveNext()` 异步状态机（新还原 176 个异步方法）+ `ConfigureAwait` 内联清理，报错下降 **-36.6%**
> - **`Mirror` 全家桶**：自动重建跨程序集 `[assembly: InternalsVisibleTo]` 并导出 `Properties/AssemblyInfo.cs`，传输层 `Mirror.Transports` 报错暴降 **-59.9%**、`SimpleWebTransport` **-45.7%**、`Mirror` 核心 **-32.3%**

### 2. 场景、组件与视觉渲染实机审计（双商业 XAPK 端到端全盘扫描）

| 工程级实测指标 | 样本 A（3D 物理射击 · URP） | 样本 B（2D 格斗联机 · Built-in） |
| :--- | :---: | :---: |
| **场景（`.unity`）外部引用完整度** | **100.00%** (`125 / 125`) | **99.99%** (`6,966 / 6,967`) |
| **预制体（`.prefab`）外部引用完整度** | **100.00%** (`108,304 / 108,304`) | **100.00%** (`18,682 / 18,682`) |
| **MonoBehaviour `m_Script` 绑定率** | **99.82%** (`76,299 / 76,434`) | **99.91%** (`3,284 / 3,287`) |
| **Inspector 序列化字段匹配度** | **100.00%** (`1,161,511 / 1,161,535`) | **99.97%–100.00%** |
| **ScriptableObject 数据资产还原** | **100.00%** (`725 / 725` 字段) | **100.00%** (`3,572 / 3,572` 字段) |
| **材质 `m_Shader` 绑定 / 残留裸 DummyShader** | **100.00%** (`151/151`) / **0 裸 Dummy** | **100.00%** (`77/77`) / **0 裸 Dummy** |
| **Shader 双管线重构（含阴影/法线/高光/Stencil/SDF）** | **38 / 38 零语法异常** | **12 / 12 零语法异常** |
| **跨程序集 `Properties/AssemblyInfo.cs` 重建** | **11 个程序集自动生成** | **15 个程序集自动生成** |
| **工具残留 / `Cpp2ILInjected` 依赖** | **0** | **0** |

---

## 极简上手流程

<p align="center">
  <img src="assets/pipeline.svg" alt="Ashura 4-Step Pipeline" width="100%"/>
</p>

1. **下载即用**：获取单文件桌面客户端 `ashura-apk-unity.exe`，无需安装、无需本机配置任何反编译或 Android 环境。
2. **注册并免费试用**：打开客户端注册账号登录，**每台新设备内测期自动赠送免费试用额度**，先用自己的真实游戏包体验还原效果。
3. **拖包一键还原**：把 `.apk` / `.apks` / `.xapk` 直接拖进窗口，客户端自动进行 4MB 分片上传并实时展示 5 阶段转换进度（解包 → IL2CPP 深度反编译 → 工程装配 → Shader 重构与离线清洗 → 打包校验）。
4. **打开完整工程**：转换完成后一键下载纯净 `.zip`，解压后在 Unity Hub 中添加工程目录，选用 `ProjectSettings/ProjectVersion.txt` 中标注的对应 Unity 版本即可离线打开！

---

## 客户端下载

> [!NOTE]
> **⏳ 正式公网版客户端封包中**  
> 当前服务端地址配置完成后，正式版单文件客户端 `ashura-apk-unity.exe`（及校验文件 `SHA256SUMS.txt`）将第一时间发布至本仓库的 [`release/`](release/README.md) 目录与 **GitHub Releases**，敬请关注仓库更新。

### 运行环境要求
- **操作系统**：Windows 10（1809+）/ Windows 11 64 位
- **运行依赖**：单文件自包含（无需安装 .NET 运行时）；界面使用系统 WebView2（Windows 11 原生内置，Windows 10 若缺失会自动提示安装官方轻量化运行库）
- **支持输入格式**：`.apk` · `.apks` · `.xapk`（Unity 2021 / 2022 / 6000，IL2CPP ARM64 / x64）

---

## 试用与授权获取

- **免费体验**：客户端内测期间为每台设备提供免费体验次数，实测效果满意后再按需开通正式授权码。
- **卡密激活**：在客户端内直接输入授权码即可实时生效，零繁琐配置。
- **获取授权 / 技术支持 / 商务合作**：
  - 联系微信 / QQ / 邮箱：`（待补充，可直接在 README 中替换为你的联系方式）`
  - 问题反馈：请直接在本仓库提交 Issue 或联系管理员。

---

## 相关文档与合规声明

- 📘 详细客户端操作、Unity 打开最佳实践与常见问题排查，请阅读 **[完整使用手册（docs/USER_GUIDE.md）](docs/USER_GUIDE.md)**。
- 📦 客户端发布目录与版本校验说明见 **[release/README.md](release/README.md)**。

> [!WARNING]
> **合法合规使用声明**  
> 本工具仅面向拥有合法权益的游戏开发者与安全研究人员，用于**自有项目源码丢失抢救、版本归档核验、兼容性排查与合法授权的技术学习研究**。请严格遵守所在国家/地区的法律法规与软件著作权协议，严禁用于任何未经授权的侵权盗版、恶意篡改或非法商业用途；一切使用后果由使用者自行承担。
