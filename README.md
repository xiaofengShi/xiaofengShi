# Xiaofeng Shi

**AI Researcher & Engineer at BAAI** · Previously ByteDance and Meituan

I build dependable foundation models for specialized domains through post-training, retrieval agents, and multimodal reasoning. Explore the selected projects below for papers, code, datasets, and models.

[Website](https://xiaofengshi.com/) · [Google Scholar](https://scholar.google.com/citations?user=DJLXJtAAAAAJ&hl=en) · [Hugging Face](https://huggingface.co/XiaofengAlg) · [ORCID](https://orcid.org/0009-0009-6052-7713) · [Email](mailto:xfshi@baai.ac.cn)

## Selected research

- **[InstructReplay](https://arxiv.org/abs/2611.32918)** `2026 preprint` — Replays an instruction-tuned model’s own replies to reduce general-capability loss during factual fine-tuning. [Code](https://github.com/xiaofengShi/InstructReplay) · [Project page](https://xiaofengshi.github.io/InstructReplay/)
- **[MechVQA / MechVL](https://arxiv.org/abs/2605.30794)** `ICML 2026` — A benchmark and domain-specialized models for understanding mechanical drawings. [Code](https://github.com/xiaofengShi/MechVQA) · [Data & models](https://huggingface.co/collections/XiaofengAlg/mechvqa)
- **[IAR](https://arxiv.org/abs/2608.20281)** `2026 preprint` — Staged post-training to internalize document knowledge, align question answering, and recover general capabilities without retrieval.
- **[SPAR / SPARBench](https://arxiv.org/abs/2507.15245)** `2025 preprint` — Multi-agent scholarly retrieval with an evaluation dataset. [Code](https://github.com/xiaofengShi/SPAR) · [Data](https://huggingface.co/datasets/XiaofengAlg/SPARBench)
- **[SciSage / SurveyScope](https://arxiv.org/abs/2506.12689)** `2025 preprint` — Multi-agent scientific survey generation and evaluation. [Code](https://github.com/FlagOpen/SciSage) · [Data](https://huggingface.co/datasets/BAAI/SurveyScope)

More work on **post-training**: [Wnuan](https://arxiv.org/abs/2608.01862) · [RAFT](https://arxiv.org/abs/2606.00147) · [SFTKey](https://arxiv.org/abs/2512.21017) · [MoSLD (COLING 2025)](https://arxiv.org/abs/2412.08946).

**Multimodal retrieval and domain models**: [ChartWalker](https://arxiv.org/abs/2606.23997) · [CareBot (AAAI 2025)](https://doi.org/10.1609/aaai.v39i24.34799) · [Aquila-Med](https://arxiv.org/abs/2406.12182).

[Full research index](https://xiaofengshi.com/research/) · [Research collaboration](https://xiaofengshi.com/about/#Collaboration) · [Published patent applications](https://xiaofengshi.com/patents/)

## Open data at BAAI

- [CCI3.0-HQ](https://huggingface.co/datasets/BAAI/CCI3-HQ) ![CCI3.0-HQ total downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fdatasets%2FBAAI%2FCCI3-HQ%3Fexpand%3DdownloadsAllTime&query=%24.downloadsAllTime&label=total%20downloads&style=flat-square) — high-quality Chinese pre-training data · [Paper](https://arxiv.org/abs/2410.18505)
- [IndustryCorpus2](https://huggingface.co/datasets/BAAI/IndustryCorpus2) ![IndustryCorpus2 total downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fdatasets%2FBAAI%2FIndustryCorpus2%3Fexpand%3DdownloadsAllTime&query=%24.downloadsAllTime&label=total%20downloads&style=flat-square) — multilingual multi-industry pre-training corpus
- [IndustryCorpus](https://huggingface.co/datasets/BAAI/IndustryCorpus) ![IndustryCorpus total downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fdatasets%2FBAAI%2FIndustryCorpus%3Fexpand%3DdownloadsAllTime&query=%24.downloadsAllTime&label=total%20downloads&style=flat-square) — the original multilingual multi-industry corpus
- [Industry Instruction](https://huggingface.co/datasets/BAAI/IndustryInstruction) ![Industry Instruction total downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhuggingface.co%2Fapi%2Fdatasets%2FBAAI%2FIndustryInstruction%3Fexpand%3DdownloadsAllTime&query=%24.downloadsAllTime&label=total%20downloads&style=flat-square) — multilingual multi-industry instruction data

## Contributions to shared projects

These are contributions to projects maintained by their respective organizations and authors:

- **[FlagAI](https://github.com/FlagAI-Open/FlagAI)** — Added the Aquila-SQL training, inference, and evaluation example. [Contribution](https://github.com/FlagAI-Open/FlagAI/commit/aed9b77c2b3448e794c66ae577361fc80db40d81)
- **[patent-disclosure-skill](https://github.com/handsomestWei/patent-disclosure-skill)** — Added inventor-based patent portfolio retrieval from CNIPA's publication system, with parsing, tests, and documentation. [Contribution](https://github.com/handsomestWei/patent-disclosure-skill/commit/49e9bd040a20c7a1aa776b924ef798ebeca0cd63)

## Agent skills and tools

- [paper-reading-skill](https://github.com/xiaofengShi/paper-reading-skill) — Agent skill for visual, source-grounded paper reading: one standalone HTML atlas of methods, equations, and experiments.
- [prompt-thinking-toolkit](https://github.com/xiaofengShi/prompt-thinking-toolkit) — A thinking-mode router for agents: 12 bounded prompt workflows (Socratic diagnosis, first principles, bidirectional steelman) packaged as a cross-agent SKILL.md for Codex, Claude Code, and Kimi Code.
- [ai-avatar-skill](https://github.com/xiaofengShi/ai-avatar-skill) — Purpose-driven AI avatars and profile pictures: Codex skill, ChatGPT prompts, examples, and crop previews.

## Earlier open source

- [CHINESE-OCR](https://github.com/xiaofengShi/CHINESE-OCR) ![CHINESE-OCR stars](https://img.shields.io/github/stars/xiaofengShi/CHINESE-OCR?style=flat-square) — Chinese scene-text detection and recognition; legacy project.
- [Image2Katex](https://github.com/xiaofengShi/Image2Katex) — Image-to-LaTeX recognition for printed and handwritten formulas.
- [DKT-TensorFlow](https://github.com/xiaofengShi/DKT-TensorFlow) — Deep knowledge tracing in TensorFlow.
