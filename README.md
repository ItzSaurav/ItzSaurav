# Saurav Mishra

Systems and software engineer in Bangalore, India (`Asia/Kolkata`). Building low-latency C++20 Linux systems, computer vision state engines, and AI-powered web platforms.

[Portfolio](https://itzsaurav.github.io/) | [Resume (PDF)](https://itzsaurav.github.io/Saurav_Mishra_Resume.pdf) | [LinkedIn](https://www.linkedin.com/in/saurav-mishra-dev/) | [Email](mailto:sauravmishra9045@gmail.com)

---

## Core Stack

- **Systems & Linux:** C++20, C, POSIX Syscalls (`mount`, `waitpid`, `socket`, `ioctl`), PID 1 Supervision, QEMU/KVM, Bash
- **AI & Computer Vision:** Python 3, FastAPI, OpenCV, Google MediaPipe, NetworkX, Groq / Gemini / Sarvam AI, Edge-TTS
- **Web & Infrastructure:** Next.js 16, React 19, TypeScript, Vite, Tailwind CSS v4, Node.js, SQLite, Firebase, GitHub Actions

---

## Featured Systems

### 1. [FreeDot Linux](https://github.com/ItzSaurav/freedot-linux) [![CI](https://github.com/ItzSaurav/freedot-linux/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzSaurav/freedot-linux)
**Custom C++20 PID 1 init supervisor and minimal bootable Linux distribution.**
- Implements virtual filesystem mounts (`/proc`, `/sys`, `/dev`, `/run`), `ioctl(SIOCSIFADDR)` network bring-up, asynchronous `SIGCHLD` zombie reaping, and DAG topological service ordering (`/etc/freedot.d/`).
- Exposes a `/run/freedot.sock` UNIX domain socket IPC server with `freedotctl` CLI and boots a 3.9 MB `initramfs` in QEMU/KVM; listed in the [XERJ Corpus Hub](https://github.com/xerj-org/xerj) as a reference C++20 PID 1 implementation.

### 2. [Sahaay & Seva Vaani (GHACK)](https://github.com/ItzSaurav/GHACK)
**Multilingual civic voice-first welfare portal and C++20 conversational AI backend.**
- High-throughput C++20 HTTP service (`cpp-httplib`, `nlohmann/json`, `libcurl`, `OpenSSL`) with automatic Unicode/lexical detection across English, Hindi, Gujarati, and Marathi.
- Integrates Groq Whisper (`whisper-large-v3`), LLaMA 3.3 (`llama-3.3-70b-versatile`), Sarvam AI (`bulbul:v3`, `saaras:v3`), and Edge-TTS with deterministic offline fallback.

### 3. [Finora](https://github.com/ItzSaurav/Finora)
**Retail fintech, counter POS, and predictive inventory intelligence platform.** ([Live Demo](https://itzsaurav.github.io/Finora/))
- Built in React 19, TypeScript, Vite, and Tailwind CSS v4 with keyboard-driven POS checkout (`F2`), Cash/UPI/Khata settlements, and Web Audio API synthetic barcode feedback.
- Includes real-time stock/expiry alerts, Khata risk scoring, distributor UPI QR invoice settlement, and a Gemini Flash restock copilot.

### 4. [CB-Watch](https://github.com/ItzSaurav/CB-watch) [![CI](https://github.com/ItzSaurav/CB-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzSaurav/CB-watch)
**Touchless Rubik's Cube timer driven by real-time computer vision heuristics.**
- Tracks 21 3D hand landmarks via MediaPipe `HandLandmarker` using Euclidean fingertip-to-wrist ratios for zero-contact actuation.
- Uses a 4-inflection trajectory state machine and HSV ROI color segmentation to reject spurious motion and verify solved cube faces.

### Additional Engineering Projects

| Project | Summary | Stack | Links |
| :--- | :--- | :--- | :--- |
| **RainVision** | Monsoon flood-aware navigation PWA with OSRM street snapping and live GPS tracking | Next.js 16, TypeScript, React-Leaflet | [GitHub](https://github.com/ItzSaurav/rainvision) |
| **MC 26.3 Autonomous Agent** | 4-layer Minecraft agent with In-JVM Baritone bridge, 50ms survival reflexes, and Model2Vec router (27/27 tests) | Python 3.12, Model2Vec, OpenAI SDK | [GitHub](https://github.com/ItzSaurav/mc-26-3-agent) |
| **Meeting Action Extractor** | Dual-engine (Regex offline + Gemini API) extractor with stdlib HTTP + FastAPI ASGI app (11/11 tests) | Python, FastAPI, Vanilla JS | [GitHub](https://github.com/ItzSaurav/meeting-action-extractor) |
| **APNA (SIH 26189)** | FIR-to-knowledge-graph criminal network analysis workstation with NetworkX centrality | FastAPI, Vis-Network, NetworkX | [Live Demo](https://sih-criminal-network-analysis.vercel.app) |

---

## Experience

- **AI Intern** — Genesys AI Technology *(Dec 2026 – Present)*: Developing AI-based solutions, AI-powered products, and automation systems across client and internal workflows.
- **AI Research Intern** — Sunny Side Up *(May 2025 – Jun 2025)*: Benchmarked 50+ AI APIs and open-source models and prototyped automated content and workspace workflows.

---

## Open Source Contributions

| Repository | Scope | Status | PR |
| :--- | :--- | :--- | :--- |
| **CONTINUUM** | Removed unreferenced duplicate memory governance guide | Merged | [PR #634](https://github.com/Under-Research-Labs/CONTINUUM/pull/634) |
| **py-harness** | Project documentation and GitHub Pages deployment guide | Merged | [PR #76](https://github.com/YauhenBichel/py-harness/pull/76) |
| **composable-data-stack** | Documented `ifNonempty` conditional interpolation semantics | Merged | [PR #560](https://github.com/RonaldHensbergen/composable-data-stack/pull/560) |
| **vscode-agent-bell** | Documented volume settings and Windows WAV audio scaling | Merged | [PR #4](https://github.com/chahe-dridi/vscode-agent-bell/pull/4) |
| **rocketmq-rust** | Added Apache 2.0 license compliance headers to RPC transport | Merged | [PR #10075](https://github.com/mxsm/rocketmq-rust/pull/10075) |
| **keel** | Audit hash-chain genesis check, HMAC-SHA256 tokens, 275-test suite, status caching | In Review | [PR #1](https://github.com/jjssmyhaks-dev/keel/pull/1) |
| **lark** | Modernized SPPF parse tree documentation to Bootstrap 5 | In Review | [PR #1638](https://github.com/lark-parser/lark/pull/1638) |
