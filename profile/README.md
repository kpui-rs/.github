<!-- @author kongweiguang -->

<p align="center">
  <img src="https://raw.githubusercontent.com/kpui-rs/.github/main/profile/assets/hero.svg" width="100%" alt="KPUI — Ultra-compact, Agent-First native UI framework and ecosystem in Rust">
</p>

<p align="center">
  <a href="https://kpui-rs.github.io/kpui-docs/"><img src="https://img.shields.io/badge/Docs-kpui--rs.github.io-6366f1?style=flat-square" alt="Official Documentation"></a>
  <a href="https://kpui-rs.github.io/kpui-docs/llms.txt"><img src="https://img.shields.io/badge/AI%20Context-llms.txt-0ea5e9?style=flat-square" alt="llms.txt AI Knowledge Base"></a>
  <a href="https://kpui-rs.github.io/kpui-docs/SKILL.md"><img src="https://img.shields.io/badge/Agent%20Skill-SKILL.md-38bdf8?style=flat-square" alt="KPUI Agent Skill"></a>
  <a href="https://github.com/kpui-rs/kpui/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0%20%2F%20GPL--3.0-334155?style=flat-square" alt="License"></a>
</p>

---

## Ecosystem / 核心仓库

| Repository | Role | Highlights | License |
| :--- | :--- | :--- | :--- |
| [**kpui-rs/kpui**](https://github.com/kpui-rs/kpui) | Core UI Framework / 核心原生框架 | 27 Cargo packages, 32B `Slot` kernel, D3D11 AOT + `64×64` CPU SIMD rasterizer, headless `kpui_test` & `kpui_mcp` | `Apache-2.0` |
| [**kpui-rs/kpui-docs**](https://github.com/kpui-rs/kpui-docs) | Official Docs / 双语官方文档站 | Bilingual (`zh-CN` / `en-US`) guides, architecture docs, [`/llms.txt`](https://kpui-rs.github.io/kpui-docs/llms.txt) & [`/SKILL.md`](https://kpui-rs.github.io/kpui-docs/SKILL.md) | `Apache-2.0` |
| [**kpui-rs/kode**](https://github.com/kpui-rs/kode) | Native Code Editor / 原生编辑器工作台 | Zero-WebView workbench built on KPUI's public extension seams (GB-scale buffer, ConPTY terminal, Git diff) | `GPL-3.0-or-later` |

## Why KPUI / 核心设计原则

- **Proportional Incremental Work** — 32-byte POD `Slot` records, flyweight style catalogs, and retained `RenderChunk`s keep localized UI updates proportional to visual delta rather than walking the full tree.
- **Agent-First Ergonomics** — Monomorphic `SlotWriter` emission without `'a` lifetime tangles, phase-guarded transactional reducers (`PhaseGuard`), source-attributed geometric linting (`KUI001`–`KUI025`), and deterministic headless verification (`kpui_test`).
- **Tiny Native Footprint** — Zero WebView, `wgpu`, `naga`, `winit`, or `tokio` in core; native `Direct3D 11 + DirectComposition` (with AOT `.cso` shaders) and opt-in CPU SIMD rendering target stripped Windows executables `<= 2.5 MB`.
- **Open-Closed Architecture** — Sealed kernel internals paired with eight public extension seams (`ComponentDriver`, `LayoutAlgorithm`, `TextBackend`, `CanvasPainter`, `RenderPass`, `ExternalSurface`, `PlatformHost`, `PluginTransport`).

## Quick Start / 快速上手

Add `kpui` via Git while in pre-release development (MSRV **Rust 1.95** / Edition 2024):

```toml
[dependencies]
kpui = { git = "https://github.com/kpui-rs/kpui", package = "kpui" }
```

Install the official AI Agent skill directly into your project:

```powershell
Invoke-WebRequest "https://kpui-rs.github.io/kpui-docs/SKILL.md" -OutFile ".agents/skills/kpui/SKILL.md"
```

---

<p align="center">
  <a href="https://kpui-rs.github.io/kpui-docs/">Documentation</a> ·
  <a href="https://github.com/kpui-rs/kpui/blob/main/ARCHITECTURE.md">Architecture</a> ·
  <a href="https://github.com/kpui-rs/kpui/blob/main/CONTRIBUTING.md">Contributing</a>
</p>
