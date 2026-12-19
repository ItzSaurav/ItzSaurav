# Saurav Mishra

Systems and software engineer (Saurav G Mishra) in Bangalore, India (`Asia/Kolkata`). Building low-latency C++20 Linux systems, computer vision state engines, and AI-powered web platforms.

[Portfolio](https://itzsaurav.github.io/) | [Resume (PDF)](https://itzsaurav.github.io/Saurav_Mishra_Resume.pdf) | [LinkedIn](https://www.linkedin.com/in/saurav-mishra-dev/) | [Email](mailto:sauravmishra9045@gmail.com)

---

## Core Stack

- **Systems & Linux:** C++20, C, POSIX Syscalls (`mount`, `waitpid`, `socket`, `ioctl`), PID 1 Supervision, QEMU/KVM, Bash
- **AI & Computer Vision:** Python 3, FastAPI, OpenCV, Google MediaPipe, Model2Vec, Groq / Gemini APIs
- **Web & Infrastructure:** Next.js 16, React 19, TypeScript, Vite, Tailwind CSS v4, Node.js, SQLite, Firebase, GitHub Actions

---

## Featured Systems

### 1. [FreeDot Linux](https://github.com/ItzSaurav/freedot-linux) [![CI](https://github.com/ItzSaurav/freedot-linux/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzSaurav/freedot-linux) — [Architecture & Docs](https://itzsaurav.github.io/freedot-linux/)
**Custom C++20 PID 1 init supervisor and minimal bootable Linux distribution.**
- Implements virtual filesystem mounts (`/proc`, `/sys`, `/dev`, `/run`), `ioctl(SIOCSIFADDR)` network bring-up, asynchronous `SIGCHLD` zombie reaping, and DAG topological service ordering (`/etc/freedot.d/`).
- Exposes a `/run/freedot.sock` UNIX domain socket IPC server with `freedotctl` CLI and boots a 3.9 MB `initramfs` in QEMU/KVM; listed in the [XERJ Corpus Hub](https://github.com/xerj-org/xerj) as a reference C++20 PID 1 implementation.

### 2. [CB-Watch](https://github.com/ItzSaurav/CB-watch) [![CI](https://github.com/ItzSaurav/CB-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzSaurav/CB-watch)
**Touchless Rubik's Cube timer driven by real-time computer vision heuristics.**
- Tracks 21 3D hand landmarks via MediaPipe `HandLandmarker` using Euclidean fingertip-to-wrist ratios for zero-contact actuation.
- Uses a 4-inflection trajectory state machine and HSV ROI color segmentation to reject spurious motion and verify solved cube faces.

### 3. [MC 26.3 Autonomous Agent](https://github.com/ItzSaurav/mc-26-3-agent)
**4-layer autonomous Minecraft 26.3 agent with real-time survival reflexes and edge routing.**
- Combines an In-JVM Baritone bridge, 50ms survival reflex loop, Model2Vec edge intent router, and async LLM planner.
- Verified with a 27/27 automated test suite in Python 3.12.

### Additional Engineering Projects

| Project | Summary | Stack | Links |
| :--- | :--- | :--- | :--- |
| **Finora** | Retail fintech, counter POS (`F2`), Khata risk scoring, and Gemini Flash restock copilot | React 19, TypeScript, Vite, Tailwind v4 | [Live Demo](https://itzsaurav.github.io/Finora/) \| [GitHub](https://github.com/ItzSaurav/Finora) |
| **RainVision** | Monsoon flood-aware navigation PWA with OSRM street snapping and live GPS tracking | Next.js 16, TypeScript, React-Leaflet | [GitHub](https://github.com/ItzSaurav/rainvision) |
| **Meeting Action Extractor** | Dual-engine (Regex offline + Gemini API) extractor with stdlib HTTP + FastAPI ASGI app (11/11 tests) | Python, FastAPI, Vanilla JS | [GitHub](https://github.com/ItzSaurav/meeting-action-extractor) |
| **FoodShare** | Community surplus food-sharing PWA with fine-grained Cloud Firestore security rules | JavaScript, Node.js, Firebase | [Live Demo](https://idp-blush.vercel.app/) \| [GitHub](https://github.com/ItzSaurav/FoodShare) |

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
| **lark** | Modernized SPPF parse tree documentation to Bootstrap 5 | In Review | [PR #1638](https://github.com/lark-parser/lark/pull/1638) |
