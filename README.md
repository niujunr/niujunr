### Hi, I'm Junru Niu (牛君儒) 👋

[![Homepage](https://img.shields.io/badge/Homepage-niujunr.github.io%2Fjunru-1f4f82?style=flat-square)](https://niujunr.github.io/junru/)
[![Live AI Usage](https://img.shields.io/badge/AI%20Usage-Live%20Dashboard-4285F4?style=flat-square)](https://niujunr.github.io/junru/usage.html)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Junru%20Niu-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/junru-niu-6a92491a7)
[![Email](https://img.shields.io/badge/Email-niujunr%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:niujunr@gmail.com)

Builder & open-source contributor working across **TypeScript**, **Python**, **AI agent workflows**, and **programmatic media & developer tooling**.

- 🎓 **Education**: M.S., **University of Pennsylvania** (2024) · B.A., **The University of Texas at Austin** (2022)
- 🌐 **Website**: [niujunr.github.io/junru/en/](https://niujunr.github.io/junru/en/) · [Live Multi-Model AI Token Usage Dashboard](https://niujunr.github.io/junru/en/usage.html)

#### 🚀 Selected Upstream Contributions
- **[googlecolab/google-colab-cli](https://github.com/googlecolab/google-colab-cli)** *(4.7k+ ★)* — [#343](https://github.com/googlecolab/google-colab-cli/pull/343) *(merged)*: Hardened `colab install`, `colab drivemount`, and `colab auth` in Google's official Colab CLI to propagate non-zero kernel exit codes, verify `data.get("success")` on Drive credential propagation, and safely quote user-supplied literals in generated kernel code—approved (*"Great change let me get this merged!"*) and merged by Google maintainer [@sethtroisi](https://github.com/sethtroisi).
- **[LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research)** *(9.8k+ ★)* — [#10478](https://github.com/LearningCircuit/local-deep-research/pull/10478) *(approved, fixes [#8759](https://github.com/LearningCircuit/local-deep-research/issues/8759))*: Fixed `SemanticScholarSearchEngine._optimize_query` so LLM conversational preambles, Markdown code fences, and stacked list/quote markers are stripped in linear time while preserving valid academic queries with colons (e.g., `COVID-19: clinical trials`), backed by 192+ targeted unit tests—approved by [@HashedViking](https://github.com/HashedViking) and [@LearningCircuit](https://github.com/LearningCircuit).
- **[remotion-dev/remotion](https://github.com/remotion-dev/remotion)** *(20k+ ★)* — [#13858](https://github.com/remotion-dev/remotion/pull/13858) *(merged, closes [#13856](https://github.com/remotion-dev/remotion/issues/13856))*: Added `serializeVtt()` to `@remotion/captions` for standard WebVTT subtitle export alongside shared serialization helpers, 46 unit tests, and official documentation—merged into `main` by founder [@JonnyBurger](https://github.com/JonnyBurger).
- **[Neywa-Labs/mlx-audio](https://github.com/Neywa-Labs/mlx-audio)** *(8k+ ★)* — [#1276](https://github.com/Neywa-Labs/mlx-audio/pull/1276) *(merged, closes [#557](https://github.com/Neywa-Labs/mlx-audio/issues/557))*: Fixed Qwen3-TTS voice-cloning validation on Apple Silicon MLX so incompatible reference-audio options on non-Base models fail fast with explicit `ValueError` / HTTP 400 diagnostics instead of silent misbehavior, backed by regression tests—approved (`LGTM`) and merged by [@lucasnewman](https://github.com/lucasnewman).
- **[remotion-dev/remotion](https://github.com/remotion-dev/remotion)** *(20k+ ★)* — [#13818](https://github.com/remotion-dev/remotion/pull/13818) *(merged, closes [#9421](https://github.com/remotion-dev/remotion/issues/9421))*: Production bug fix hardening `@remotion/lambda` site deployment against broken, cyclic, and upload-stage directory symlinks. Consolidated validation, hashing, and S3 upload into a unified module with cross-platform POSIX/Windows error mapping, unit/integration tests, and docs—merged directly into `main` with zero revisions by founder [@JonnyBurger](https://github.com/JonnyBurger).

#### 🔧 Focus Areas
- **AI Engineering & Multimodal Pipelines** — Agent workflows, structured research & extraction, programmatic video rendering, and local inference tooling
- **Data & Automation Tooling** — High-throughput pipelines, telemetry dashboards, and read-only monitoring systems
- **Production-Driven Upstream Fixes** — Root-cause fixes, cross-platform edge-case hardening, and regression test coverage in tools I ship with

#### ✍️ Selected Writing
- **[From Shou Chew to Jensen Huang: How the U.S. Congress Has Tamed Corporate Giants Over 115 Years](https://mp.weixin.qq.com/s/RqCfp5cEtdX-91OOezBlJA)** *(100K+ reads)* — 13,500-word Chinese essay & 41-minute podcast episode on congressional hearings and tech giants.

#### 🛠️ Core Stack
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

#### 🧭 Engineering Principles
- **Reproduce first**: Every bug fix starts with a minimal failing regression test.
- **Fix the root cause**: Harden all affected boundaries instead of patching a single symptom.
- **Clarity over cleverness**: Prefer clean abstractions, explicit edge-case handling, and clear diagnostics.

---

### 中文简介

你好，我是 **牛君儒（Junru Niu）**，工程师与开源贡献者，日常围绕 **TypeScript / Python**、**AI Agent 工作流**、**自动化视频渲染与开发者工具** 展开实践。

- 🎓 **教育背景**：**宾夕法尼亚大学** 硕士（MS, 2024） · **得克萨斯大学奥斯汀分校** 学士（BA, 2022）
- 🌐 **个人主页**：[niujunr.github.io/junru/](https://niujunr.github.io/junru/) · [个人 AI 用量实时看板](https://niujunr.github.io/junru/usage.html)（每日自动统计多模型 Token 用量）
- 🚀 **代表性开源贡献**：
  - **[googlecolab/google-colab-cli](https://github.com/googlecolab/google-colab-cli)**（`4.7k+ ★`）— [#343](https://github.com/googlecolab/google-colab-cli/pull/343)：完善 Google 官方 Colab CLI 中 `colab install` / `colab drivemount` / `colab auth` 的自动化执行链路，补齐远程 Kernel 非零退出码透传、Drive 凭证下发 `success` 状态校验与用户字面量安全转义，获 Google 维护者 [@sethtroisi](https://github.com/sethtroisi) 评价 *"Great change let me get this merged!"* 并合入主干。
  - **[LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research)**（`9.8k+ ★`）— [#10478](https://github.com/LearningCircuit/local-deep-research/pull/10478)（已获维护者批准，Fixes [#8759](https://github.com/LearningCircuit/local-deep-research/issues/8759)）：修复 `SemanticScholarSearchEngine._optimize_query` 中 LLM 闲聊前缀、Markdown 代码围栏与嵌套列表标记误传及误伤含冒号学术检索词（如 `COVID-19: clinical trials`）的问题，线性时间归一化并补齐 192+ 项专项回归测试，已获维护者 [@HashedViking](https://github.com/HashedViking) 与 [@LearningCircuit](https://github.com/LearningCircuit) 批准（`APPROVED`）。
  - **[remotion-dev/remotion](https://github.com/remotion-dev/remotion)**（`20k+ ★`）— [#13858](https://github.com/remotion-dev/remotion/pull/13858)（Closes [#13856](https://github.com/remotion-dev/remotion/issues/13856)）：为 `@remotion/captions` 新增官方导出 API `serializeVtt()` 以支持标准 WebVTT 字幕序列化，抽离共享序列化逻辑并补齐 46 项单元测试与官方文档，由创始人 [@JonnyBurger](https://github.com/JonnyBurger) 合入主干。
  - **[Neywa-Labs/mlx-audio](https://github.com/Neywa-Labs/mlx-audio)**（`8k+ ★`）— [#1276](https://github.com/Neywa-Labs/mlx-audio/pull/1276)（Closes [#557](https://github.com/Neywa-Labs/mlx-audio/issues/557)）：修复 Apple Silicon MLX 语音框架中非 Base 版 Qwen3-TTS 模型传入语音克隆参考音频时不报错的问题，改为快速抛出明确的 `ValueError` / HTTP 400 诊断并补齐回归测试，获维护者 [@lucasnewman](https://github.com/lucasnewman) 批准（`LGTM`）合入主干。
  - **[remotion-dev/remotion](https://github.com/remotion-dev/remotion)**（`20k+ ★`）— [#13818](https://github.com/remotion-dev/remotion/pull/13818)（Closes [#9421](https://github.com/remotion-dev/remotion/issues/9421)）：统一修复 `@remotion/lambda` 站点部署链路在校验、哈希与 S3 上传三阶段的目录软链与坏软链问题，补齐 POSIX / Windows 跨平台错误映射、单元/集成测试与官方文档，由创始人 [@JonnyBurger](https://github.com/JonnyBurger) 零返工直接合入主干。
- ✍️ **精选写作**：[《从周受资到黄仁勋：3.6万亿算力帝王国会山受审，美国国会115年驯服商业巨头的宪政铁律》](https://mp.weixin.qq.com/s/RqCfp5cEtdX-91OOezBlJA)（1.35 万字长文 + 41 分钟播客，阅读突破 **10 万+**）。
