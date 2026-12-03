<p align="center">
  <img src="assets/banner.svg" alt="Ashura APK to Unity Banner" width="100%"/>
</p>

<p align="center">
  <a href="README.md">简体中文</a> &nbsp;|&nbsp; <strong>English</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-v9%20Full--Stack%20Edition-38e8ff?style=for-the-badge&labelColor=0b1229" alt="Engine v9"/>
  <img src="https://img.shields.io/badge/Unity-2021%20%7C%202022%20%7C%206000-8b5cf6?style=for-the-badge&labelColor=0b1229" alt="Unity Support"/>
  <img src="https://img.shields.io/badge/IL2CPP-ARM64%20%7C%20x64%20(v27--v39)-34d399?style=for-the-badge&labelColor=0b1229" alt="IL2CPP Support"/>
  <img src="https://img.shields.io/badge/Core%20STRICT-97.72%25%20(0%20Stub)-ec4899?style=for-the-badge&labelColor=0b1229" alt="Core STRICT 97.72%"/>
  <img src="https://img.shields.io/badge/Platforms-Win7%20%7C%20Win10%20%7C%20Win11%20%7C%20Linux-f59e0b?style=for-the-badge&labelColor=0b1229" alt="Win7 Win10 Win11 Linux"/>
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#how-it-compares">Comparison</a> •
  <a href="#architecture--technology-stack">Tech Stack</a> •
  <a href="#verified-benchmarks-zero-stubs">Benchmarks</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#downloads--platform-support">Downloads</a> •
  <a href="#tool-neutrality--disclaimer">Disclaimer</a>
</p>

---

## Overview

**Ashura APK → Unity** is a cross-platform desktop client for deep reconstruction and analysis of **Unity IL2CPP** builds (`.apk` / `.apks` / `.xapk`).  
Simply drop a package into the client, and the v9 engine reconstructs native `libil2cpp.so` machine code, metadata, scene hierarchies, assets, and shaders into a **clean, self-contained, offline-openable Unity project**.

> **Four Engineering Guarantees:**
> 1. **Zero Stubs, Zero Logic Deletion**: Never inflates compile rates with `return default;`, `throw null;`, or deleted method bodies. Every recovered method is genuinely reconstructed from native instructions and metadata.
> 2. **Core Third-Party Runtime Libraries Preserved**: Automatically strips extraneous analytics/ad/attribution SDKs while preserving and deeply recovering essential runtime libraries including `Cinemachine`, `UniTask`, `Mirror` (`Components` / `Transports` / `Examples`), `DOTween`, `LeanTween`, `Newtonsoft.Json`, `SimpleWebTransport`, `kcp2k`, and `Telepathy`.
> 3. **High-Fidelity Scenes, Prefabs & Dual-Pipeline Shaders**: Preserves original `.meta` GUID bindings across scenes, prefabs, ScriptableObjects, and Inspector fields, while rebuilding renderable pure-HLSL shaders for both **URP** and **Built-in RP** (zero pink `DummyShader` fallbacks).
> 4. **100% Offline-Ready Output**: Cleans external registries, cloud project bindings, and tool artifacts so the exported Unity project opens locally with zero network dependency.

---

## How It Compares

| Dimension | Conventional Dummy-DLL / Unpackers | **Ashura APK → Unity (v9 Engine)** |
| :--- | :--- | :--- |
| **Core C# Logic** | Empty stub signatures or raw pointer gibberish that fails to compile | **97.72% STRICT Roslyn recompilation** · **98.18% 0-Marker** · **0 stubs** · **0 class-level structural errors** |
| **Third-Party Runtime Libraries** | Truncated completely or broken with thousands of readonly/async/interface errors | **Preserved & deeply recovered**: `Cinemachine`, `Newtonsoft.Json`, `UniTask`, `LeanTween`, `DOTween`, and the full `Mirror` ecosystem reach **91.42%–94.30% STRICT**, with automatic cross-assembly `[assembly: InternalsVisibleTo]` reconstruction |
| **Scene / Prefab / Inspector** | Missing scripts, zeroed serialized fields, broken event references | **99.99%–100%** external asset references · **99.19%–99.91%** `MonoBehaviour` bindings · **99.97%–100%** Inspector field matches · **100%** `ScriptableObject` recovery |
| **Materials & Shaders** | Bare `DummyShader` placeholders causing pink materials, broken UI masks, blurry SDF text | **Dual-RP (URP + Built-in) pure HLSL reconstruction** with `ShadowCaster`, normal maps, specular/PBR approximation, UI `Stencil` masking, and TMP SDF anti-aliasing — **0 bare DummyShaders** |
| **Output Hygiene** | Polluted with extraneous SDK errors, leftover tool references, and online registry errors | Clean offline `manifest.json`, scrubbed cloud IDs, **0 leftover tool dependencies** |
| **Cross-Platform Client** | Manual CLI setup tied to a single OS | **Single-file portable clients** for **Windows 7 SP1, Windows 10, Windows 11, and Linux (x64)** — zero runtime pre-install required |

---

## Architecture & Technology Stack

Rather than shallow metadata dumping, **Ashura v9** executes a multi-stage **compiler mid-end + AST semantic rewriting + Unity asset graph reconstruction** pipeline:

| Layer | High-Level Capabilities & Stack |
| :--- | :--- |
| **Binary & Metadata Frontend** | High-performance modern `.NET` native/managed binary analysis supporting ELF (ARM64) and PE (x64) instruction lifting across IL2CPP Metadata v27–v39 (**Unity 2021 / 2022 / 6000**) |
| **Mid-End SSA IR & Fixed-Point Solver** | Pruned **SSA (Static Single Assignment)** intermediate representation with multi-pass fixed-point type inference, ABI calling-convention & SIMD/HFA vector reconstruction, pointer/struct-array loop analysis, generic layout resolution, and exception control-flow recovery |
| **C# AST Pipeline & Roslyn Verification** | Multi-pass C# AST semantic transforms paired with **Roslyn compiler diagnostics** for strict semantics-preserving validation (async state machines, collection inlining, default interface method lowering, backing-field encapsulation, and cross-assembly friend visibility) |
| **Unity Asset Graph & Dual-RP HLSL** | Full serialized object graph export preserving original `.meta` GUIDs, paired with automated **URP + Built-in** pure **HLSL** shader generation (shadow casting, tangent-space normal maps, specular approximation, UI stencil clipping, and SDF text rendering) |
| **Cross-Platform Portable Client** | **WPF + WebView2** native desktop experience on Windows 10/11 (with automatic fallback if WebView2 is absent), plus a zero-dependency single-file local loopback architecture (**HTTP/1.1 + SSE + per-session high-entropy CSRF token**) for **Windows 7 SP1** and **Linux x64**, protected by **DPAPI / AES-256-GCM** local session storage and **4 MB chunked streaming** |

---

## Verified Benchmarks (Zero Stubs)

Measured across **3 large-scale Unity IL2CPP ARM64 builds** spanning **Unity 2022.3 LTS** and **Unity 6000.3** (covering un-obfuscated, heavily obfuscated, and metadata-encrypted targets) under full-assembly, shadow-free **Roslyn STRICT** recompilation:

### 1. Core Assemblies & Key Third-Party Runtime Libraries

| Benchmark Suite | Methods | Stubs | Class Errors | **STRICT Recompile** | **0-Marker STRICT** | **Non-Trivial Tier-1** | **Tier-1 Executable Stmts** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Core Assemblies Combined** (`Assembly-CSharp`, etc.) | 44,189 | **0 (0.00%)** | **0** | **97.72%** (`43,182`) | **98.18%** | **95.63%** | **544,281** |
| **Camera & Serialization** (`Cinemachine + Newtonsoft.Json`) | 5,247 | **0 (0.00%)** | **1** | **91.42%** (`4,797`) | **93.71%** | **81.80%** | **45,986** |
| **Async / Tween / Networking** (`UniTask + LeanTween + DOTween + Mirror`) | 5,935 | **0 (0.00%)** | **3** | **94.20%** (`5,591`) | **95.10%** | **91.77%** | **45,132** |
| **Full Mirror Networking Stack** (`Mirror + Components + Transports + Examples`) | 10,679 | **0 (0.00%)** | **1** | **94.30%** (`10,070`) | **95.24%** | **91.83%** | **77,589** |

> **v9 Runtime Library Error Reduction Highlights (End-to-End Full Project Builds):**
> - **`UniTask`**: **-86.9%** compile errors (`812 → 106`) via C# 8 DIM lowering & obfuscated nested generic reconciliation
> - **`LeanTween` & `DOTween`**: **-76.0%** and **-42.8%** errors via delegate constructor splitting & nested static struct recovery
> - **`Cinemachine`**: **-41.4%** errors via ECMA-335 block termination closure & nested struct-array field recovery
> - **`Newtonsoft.Json`**: **-36.6%** errors with 176 real `IAsyncStateMachine.MoveNext()` bodies recovered
> - **`Mirror` Ecosystem**: automatic `[assembly: InternalsVisibleTo]` (`Properties/AssemblyInfo.cs`) reconstruction — `Mirror.Transports` **-59.9%**, `SimpleWebTransport` **-45.7%**, `Mirror` core **-32.3%**

### 2. End-to-End Project Asset & Rendering Audit

| Project Audit Metric | Sample A (3D · URP) | Sample B (2D Multiplayer · Built-in) |
| :--- | :---: | :---: |
| **Scene (`.unity`) External Reference Integrity** | **100.00%** (`125 / 125`) | **99.99%** (`6,966 / 6,967`) |
| **Prefab (`.prefab`) External Reference Integrity** | **100.00%** (`108,304 / 108,304`) | **100.00%** (`18,682 / 18,682`) |
| **`MonoBehaviour` `m_Script` Binding** | **99.82%** (`76,299 / 76,434`) | **99.91%** (`3,284 / 3,287`) |
| **Inspector Serialized Field Match** | **100.00%** (`1,161,511 / 1,161,535`) | **99.97%–100.00%** |
| **`ScriptableObject` Field Recovery** | **100.00%** (`725 / 725`) | **100.00%** (`3,572 / 3,572`) |
| **Material `m_Shader` Binding / Bare DummyShaders** | **100.00%** (`151/151`) / **0 bare** | **100.00%** (`77/77`) / **0 bare** |
| **Dual-RP Shader Reconstruction** | **38 / 38 (0 syntax errors)** | **12 / 12 (0 syntax errors)** |
| **Reconstructed `Properties/AssemblyInfo.cs`** | **11 assemblies** | **15 assemblies** |
| **Leftover Tool Artifacts / External Injections** | **0** | **0** |

---

## Quick Start

<p align="center">
  <img src="assets/pipeline.svg" alt="Ashura 4-Step Pipeline" width="100%"/>
</p>

1. **Download & Launch**: Grab the single-file client for your OS — no installation or local SDK setup required.
2. **Drop Package**: Follow the in-app interface, then drag & drop your `.apk`, `.apks`, or `.xapk` into the window (4 MB chunked streaming with 5-stage live progress).
3. **Download Offline Project**: Once complete, download and extract the standalone `.zip` archive to an ASCII-only folder path.
4. **Open in Unity Hub**: Check `ProjectSettings/ProjectVersion.txt` for the matching Unity version and open the folder directly in Unity Hub (works 100% offline).

---

## Downloads & Platform Support

> [!TIP]
> **🚀 v9.0.0 Cross-Platform Single-File Clients Are Available!**  
> Visit **[Releases v9.0.0](https://github.com/ashurahen123/ashura-apk-unity/releases/tag/v9.0.0)** or use the direct links below, and verify checksums against [`release/SHA256SUMS.txt`](release/SHA256SUMS.txt).

| Operating System | Direct Download | Notes |
| :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | [`ashura-apk-unity-win10-11-x64.exe`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-win10-11-x64.exe) | Native frameless desktop window; seamlessly falls back to standalone browser-app mode if WebView2 is absent on older Win10 |
| **Windows 7 SP1 / 8 / 10 / 11 (x64)** | [`ashura-apk-unity-win7-x64.exe`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-win7-x64.exe) | Built for broad legacy Windows compatibility (~32 MB), zero WebView2 and zero pre-installed .NET required |
| **Linux (x64 — Ubuntu / Debian / Arch / Fedora / CentOS / WSL)** | [`ashura-apk-unity-linux-x64`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/ashura-apk-unity-linux-x64) | Standalone 64-bit ELF (~38 MB). Run `chmod +x ./ashura-apk-unity-linux-x64 && ./ashura-apk-unity-linux-x64` (supports `--no-browser --port=18765` for headless/SSH use) |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/ashurahen123/ashura-apk-unity/releases/download/v9.0.0/SHA256SUMS.txt) | SHA-256 verification manifest |

### Supported Inputs
- `.apk` · `.apks` · `.xapk` (**Unity 2021 / 2022 / 6000**, IL2CPP Metadata v27–v39, ARM64 / x64)

---

## Tool Neutrality & Disclaimer

> [!IMPORTANT]
> **Neutral Technical Tool · Sole User Responsibility**
> 1. **Strictly Technical Utility**: This repository distributes a neutral Unity IL2CPP build analysis and project reconstruction client. It does not bundle, host, or link to any third-party packages, copyrighted assets, or source code.
> 2. **Intended Use**: Designed for **recovering lost source/assets of your own Unity projects, archival build verification, compatibility diagnostics, and lawfully authorized technical research**.
> 3. **User Assumes Full Responsibility**: A tool itself is neutral. **How you use this software, what input files you supply, and how you store, modify, or handle any generated output are solely your responsibility.** The authors and maintainers bear no liability for misuse.
> 4. **Compliance**: Ensure you have legal rights or explicit authorization for every file you process, and comply with all applicable local laws and copyright regulations. If you do not agree to these terms, do not download or use this software.
