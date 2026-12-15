<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="William Echo — AI Agent Systems &amp; Developer Tooling" src="./assets/banner-light.svg" width="100%" />
</picture>

<br />

Engineer at **Pluto Technology Co., Ltd**, focusing on **LLM agent infrastructure**, **context engineering**, and **developer tooling** across Python, Rust, TypeScript, and C++.

<sub>专注于 AI Agent 基础设施、上下文状态治理与开发者工具链建设。</sub>

---

### Selected Projects

| Project | Stack | Overview |
| --- | --- | --- |
| [**CtxTTL-OSS**](https://github.com/qinghuanandejiangshi/CtxTTL-OSS) | `Python` | Lifecycle-aware context middleware for long-running LLM agents — tracks active state (`assert`, `supersede`, `retract`, `expire`) and compiles deterministic, budget-bounded model requests via OpenAI-compatible HTTP, MCP, or Python port.<br/><sub>面向长周期 LLM Agent 的上下文生命周期中间件，按有效状态确定性编译请求。</sub> |
| [**Hermes-one-clink**](https://github.com/qinghuanandejiangshi/Hermes-one-clink) | `PowerShell` | Zero-friction Windows one-click installer and GUI launcher for Hermes Agent + WebUI, featuring offline packaging, checkpoint-resumable setup, and domestic mirror support.<br/><sub>Hermes Agent Windows 一键部署与可视化启动工具包。</sub> |
| [**StatEase**](https://github.com/qinghuanandejiangshi/StatEase) | `Python` | No-code desktop statistical analysis workbench for researchers — covers data cleaning, hypothesis testing (t-test, ANOVA), regression, PCA, and visualization out of the box.<br/><sub>面向科研人员与学生的轻量级零代码桌面统计分析工具。</sub> |

---

### Open Source Contributions

I regularly contribute reliability, security, and runtime correctness fixes to open-source AI agent tools and developer ecosystems — **[47 merged PRs across 15 repositories](https://github.com/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged)**.

| Repository | Lang | Merged | Highlights |
| --- | --- | :---: | --- |
| [**erkamyaman/sleepytoken**](https://github.com/erkamyaman/sleepytoken/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `Rust` | 17 | Decoupled scheduler & CLI `init`/`config`, Apple Reminders & Obsidian sources, Homebrew release generator, Windows CI matrix, atomic auth & usage tracking fixes |
| [**EvolvingLMMs-Lab/the-harness**](https://github.com/EvolvingLMMs-Lab/the-harness/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `Python` | 5 | Host-tool argument schema validation, `harness.sdk` migration, TUI thinking state alignment, wake retry spin hardening |
| [**NVlabs/nanolize**](https://github.com/NVlabs/nanolize/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `Python` | 4 | Transitive Node manifest scanning, symlink ancestor safety checks, verification baseline integrity, UTF-8 BOM handling in INI configs |
| [**erkamyaman/safe-anything**](https://github.com/erkamyaman/safe-anything/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `Rust` | 4 | Java taint / SQLi boundary fixes, secret snippet leak prevention, TOML multiline escape parsing, OSV GIT range filtering |
| [**agnogad/ohmyrust**](https://github.com/agnogad/ohmyrust/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `Rust` | 3 | Target dependency subtable deduplication, Rust line-continuation escape scoping, nested `target/` cleanup |
| [**anomalyco/tear**](https://github.com/anomalyco/tear/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `TypeScript` | 2 | Model-based testing `null` vs missing key diff/replay accuracy, Cloudflare queue structured codec buffer & `Invalid Date` handling |
| [**redhat-et/ripwire**](https://github.com/redhat-et/ripwire/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `C++` | 2 | Inherited Python hook dead-override false positives and runnable test-map script detection |
| [**genspark-ai/genoffice**](https://github.com/genspark-ai/genoffice/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `TypeScript` | 2 | Spreadsheet pivot source inference from single-cell selection and PPTX schema validation for paths with spaces |
| [**tashfeenahmed/freellmapi**](https://github.com/tashfeenahmed/freellmapi/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `TypeScript` | 2 | Health probe transport warning deduplication and client integration documentation |
| [**openclaw/openclaw**](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `TypeScript` | 1 | Fixed gateway WeChat QR login provider routing |
| [**headroomlabs-ai/headroom**](https://github.com/headroomlabs-ai/headroom/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged) | `Python` | 1 | Preserved host file ownership under rootless Podman installs |

<sub>Also contributed merged fixes to <a href="https://github.com/QwenAudio/qwen-audio-agent/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged">QwenAudio/qwen-audio-agent</a>, <a href="https://github.com/vitali87/code-graph-rag/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged">vitali87/code-graph-rag</a>, <a href="https://github.com/cheaper-inference/OmniRoute/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged">cheaper-inference/OmniRoute</a>, and <a href="https://github.com/azrtydxb/procoder/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged">azrtydxb/procoder</a>.</sub>

---

### Focus & Tooling

- **Agent Infrastructure** — Context lifecycle management, deterministic request compilation, MCP control planes, LLM routing & harnesses
- **Engineering Quality** — Static analysis, security rule engines, model-based testing, cross-platform CLI/TUI & desktop tooling
- **Languages** — Python · Rust · TypeScript · C++

---

<p align="right">
  <sub>
    <a href="https://github.com/qinghuanandejiangshi/CtxTTL-OSS">CtxTTL-OSS</a> ·
    <a href="https://github.com/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Amerged">All Merged PRs</a> ·
    <a href="https://github.com/pulls?q=is%3Apr+author%3Aqinghuanandejiangshi+is%3Aopen">Open PRs</a>
  </sub>
</p>
