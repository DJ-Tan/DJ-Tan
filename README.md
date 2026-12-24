<a href="https://dj-tan.github.io">
  <img src="assets/header.svg" width="100%" alt="Daren Tan, AI software engineer. Operator profile DT-001.">
</a>

<p align="center">
  <a href="https://dj-tan.github.io"><img src="https://img.shields.io/badge/portfolio-dj--tan.github.io-ffb700?style=flat-square&labelColor=13110d" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/darenjustin"><img src="https://img.shields.io/badge/linkedin-darenjustin-ffb700?style=flat-square&labelColor=13110d" alt="LinkedIn"></a>
  <a href="mailto:darenjustintanjh@gmail.com"><img src="https://img.shields.io/badge/email-say%20hello-ffb700?style=flat-square&labelColor=13110d" alt="Email"></a></p>

I'm an AI software engineer at DSO National Laboratories in Singapore. I work on both halves of large-model training: the data pipeline that feeds the GPUs, and the training runs themselves. That work lives on air-gapped clusters, so most of what you'll find here is what I build after hours.

### `PNL.01` &nbsp;Current mission

```text
$ status --operator dt-001

  models    continued pre-training of dense 7B–30B multimodal models
            on multi-node H100 clusters with Megatron-LM and DeepSpeed
  latest    Qwen3.5 backbone + an audio encoder modelled on Qwen3-Omni's
  data      kuro: 10M+ samples / 50+ TB, deduplicated, labelled, export-ready
  agents    a Claude research loop: papers → variants → training → eval
  crew      mentored a YDSP student team to Silver at ISEF 2025
```

### `PNL.02` &nbsp;Star charts

<p>
  <a href="https://github.com/DJ-Tan/orbit-orchard"><img src="assets/card-orbit-orchard.svg" width="49%" alt="orbit-orchard: gravity-slingshot puzzle game for the browser"></a>
  <a href="https://github.com/DJ-Tan/sigil-strike"><img src="assets/card-sigil-strike.svg" width="49%" alt="sigil-strike: two-player hand-sign fighter read live from a webcam"></a>
  <a href="https://dj-tan.github.io/#kuro"><img src="assets/card-kuro.svg" width="49%" alt="kuro: training-data platform for a 50+ TB multimodal corpus (demo video)"></a>
  <a href="https://github.com/DJ-Tan/Orbital"><img src="assets/card-pillbot.svg" width="49%" alt="PillBot: Android companion app for an automated pill dispenser"></a>
</p>

<sub>&gt; orbit-orchard is playable at <a href="https://orbit-orchard.web.app">orbit-orchard.web.app</a></sub>

#### kuro, in motion

<a href="https://dj-tan.github.io/#kuro"><img src="assets/kuro-demo.gif" width="100%" alt="Tour of the kuro interface: dashboard, sample explorer, job queue, label review, export recipes and experiment tracking"></a>

kuro turns scattered image, video, audio and text data into deduplicated, labelled, training-ready shards, with no network access. Recent additions:

- **Job queue** with a priority lane, sending GPU stages to Run:ai and the rest to a local worker
- **Evaluate page** that submits lmms-eval runs and collects the scores
- **MCP server**, so an LLM client can read the catalog, watch jobs and start guarded commands

<sub>&gt; recorded on synthetic demo data &nbsp;·&nbsp; <a href="https://dj-tan.github.io/#kuro">watch the full-resolution video</a> &nbsp;·&nbsp; source is private, access on request</sub>

### `PNL.03` &nbsp;Toolkit

| Layer | Stack |
|---|---|
| **Training** | PyTorch · Megatron-LM · DeepSpeed (ZeRO-2/3) · FlashAttention · vLLM |
| **Post-training** | SFT · LoRA · GRPO · KTO · lmms-eval |
| **Data** | Ray · DuckDB · Parquet / PyArrow · CLIP · Grounding DINO · SAM-3 |
| **Agents** | Claude API · MCP servers · Claude Code · RAG |
| **Infra** | Docker · Kubernetes (Run:ai) · GitLab CI/CD · Weights & Biases |

<p align="center"><sub><code>station :: dt-001</code> &nbsp;·&nbsp; open to interesting missions &nbsp;·&nbsp; signal will be returned</sub></p>
