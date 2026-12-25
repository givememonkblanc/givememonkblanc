<h1 align="center">givememonkblanc</h1>

<p align="center">
  <em>Transport-layer &amp; edge-AI systems.</em><br/>
  Multipath QUIC for mobility · MQTT-over-QUIC for AIoT · real-world computer vision.
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-systems-dea584?logo=rust&logoColor=black">
  <img alt="QUIC" src="https://img.shields.io/badge/QUIC-transport-5b21b6">
  <img alt="Go" src="https://img.shields.io/badge/Go-quic--go-00ADD8?logo=go&logoColor=white">
  <img alt="C" src="https://img.shields.io/badge/C-picoquic-283593">
  <img alt="Python" src="https://img.shields.io/badge/Python-PyTorch%20%2F%20YOLO-3776AB?logo=python&logoColor=white">
  <img alt="Edge" src="https://img.shields.io/badge/Edge-ESP32%20%2F%20TinyML-e11d48">
</p>

---

I work at the seam between **how bytes move** and **how machines decide** — pushing
Multipath QUIC into mobility and edge networks, and putting deep-learning vision
to work on the messy signals of the real world.

### 🌊 Manta — Open-Source AI Coding Ecosystem

| Project | What it is |
|---|---|
| **[manta-ide](https://github.com/givememonkblanc/manta-ide)** | **Parallel Git worktree desktop workspace** for coding agents — native Windows PowerShell (ConPTY), inline diff review comments sent straight to the agent, bundled Rust CLI, Apache-2.0. |
| **[manta](https://github.com/givememonkblanc/manta)** | Scratch-built **Rust coding agent CLI** — full-screen `ratatui` TUI, parallel DAG tool execution, verified repair loops, and ACP server. |
| **[remora](https://github.com/givememonkblanc/remora)** | **Local LLM gateway & cost router** — adaptive coding-model routing and usage telemetry for Manta CLI & IDE. |
| **[fin](https://github.com/givememonkblanc/fin)** | **Local-first personal assistant** — approval cards before every action, SQLite audit log, single Rust binary bundling Manta CLI. |
| **[manta-lab](https://github.com/givememonkblanc/manta-lab)** | **Evaluation & observation suite** — Coral (datasets), Arena (multi-turn & red-team benchmarks), Reef (traces & trajectory export), Tide (automated flywheel CI), and `manta-stack.sh`. |
| **[manta-train](https://github.com/givememonkblanc/manta-train)** | **Model training & data flywheel** — PyTorch LoRA/QLoRA training, fail-closed trajectory curation, and zero-regression GGUF promotion/rollback for `remora-serving`. |

### 🛰️ Transport — Multipath QUIC for mobility & edge

| Project | What it is |
|---|---|
| **[mp-quic-go](https://github.com/givememonkblanc/mp-quic-go)** | Draft-21 **Multipath QUIC in Go** — per-path connection IDs & packet-number spaces, `PATH_*` frames, path-ID-mixed AEAD. Verified end-to-end on hardware over Wi-Fi + cellular. |
| **[mpquic-amr](https://github.com/givememonkblanc/mpquic-amr)** | Adaptive MP-QUIC mobility framework on **Picoquic** — an RTT/Loss/Bandwidth **Path Quality Index** driving fast failover for **autonomous mobile robots**, validated on Raspberry Pi testbeds. |
| **[aiot-quic-hybrid](https://github.com/givememonkblanc/aiot-quic-hybrid)** | **MQTT-over-QUIC** hybrid transport for edge AIoT — an ESP32-S3 presence sensor running on-device **TinyML**; reliable control on streams, loss-tolerant telemetry on datagrams. |

### 👁️ Vision & ML — deep learning on real-world signals

| Project | What it is |
|---|---|
| **[SeaFogNet](https://github.com/givememonkblanc/SeaFogNet)** | ROI-based deep learning for **maritime fog detection** — horizon-referenced regions estimate visibility-based risk from coastal CCTV. *Published, J-KICS 2025.* |
| **[smartfarm-pest-detection](https://github.com/givememonkblanc/smartfarm-pest-detection)** | End-to-end **YOLO** pest-detection service (aphid · thrips · whitefly) — training pipeline, Flask inference server, mobile capture → dashboard. |
| **[vms-src](https://github.com/givememonkblanc/vms-src)** | A **Video Management System** built piece by piece — RTSP ingest → HLS playback → YOLO detection → events, all runnable on CPU. |
| **[datamining](https://github.com/givememonkblanc/datamining)** | Customer-value regression — EDA, clustering, cluster-stratified **XGBoost**, and a **FAISS RAG** baseline with full error analysis. |

### ☁️ Platform

| Project | What it is |
|---|---|
| **[vMachine](https://github.com/givememonkblanc/vMachine)** | **Virtualization Operations Platform** — OpenStack / Kubernetes VM lifecycle & readiness engine with VMware migration assessment, on an async FastAPI core. |

---

<p align="center">
  <img alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=givememonkblanc&show_icons=true&hide_border=true&count_private=true&include_all_commits=true&theme=transparent">
  &nbsp;
  <img alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=givememonkblanc&layout=compact&hide_border=true&langs_count=6&theme=transparent">
</p>
