# Saurav Mishra

Systems and software engineer based in Bangalore, India. Operating across the software stack—from low-latency C++20 Linux kernel initialization, PID 1 supervisors, and async C++20 HTTP services to real-time computer vision state engines, AI voice pipelines, and distributed web platforms.

[Portfolio](https://itzsaurav.github.io/) | [Resume (PDF)](https://itzsaurav.github.io/Saurav_Mishra_Resume.pdf) | [LinkedIn](https://linkedin.com/in/saurav-mishra-812259364) | [Email](mailto:sauravmishra9045@gmail.com)

---

## Technical Taxonomy

### Systems, OS & Kernel Engineering
- **Languages & Runtimes:** C++20, C, Rust, POSIX Shell, Bash
- **Operating Systems & Virtualization:** Linux Kernel Bootstrap, QEMU / KVM, BusyBox Userspace, Initramfs Packaging
- **Syscalls & POSIX Primitives:** `mount(2)`, `waitpid(WNOHANG)`, `socket(AF_UNIX)`, `ioctl(SIOCSIFADDR)`, `reboot(RB_POWER_OFF)`
- **Architectures:** PID 1 Supervisor Loops, DAG Topological Sort Dependency Graphs, Async C++20 HTTP Services (`cpp-httplib`, `libcurl`, `OpenSSL`), Virtual Filesystems (`/proc`, `/sys`, `/dev`, `/run`), UNIX Domain Socket IPC

### AI, Computer Vision & Intelligent Runtimes
- **Languages & Frameworks:** Python 3, FastAPI, OpenCV, Google MediaPipe, NetworkX
- **Algorithms & Graph Science:** 21 3D Joint Landmark Tracking, Euclidean Spatial Distance Vectors, HSV ROI Color Segmentation, Graph Centrality (Degree, Betweenness, PageRank)
- **Voice, Speech & Routing:** Multi-Inflection Trajectory State Machines, Local Hybrid Model Routing (Cactus Needle 2, Model2Vec), Groq Cloud (`llama-3.3-70b-versatile`, `whisper-large-v3`), Sarvam AI (`bulbul:v3`, `saaras:v3`), Edge-TTS

### Distributed Web Platforms, Fintech & Security
- **Web Technologies:** Next.js 16 (App Router), React 19, TypeScript, Vite, Tailwind CSS v4, Vis-Network, React-Leaflet
- **Routing & Real-Time Telemetry:** OSRM Street-Grid Snapping, Turn-by-Turn GPS State Machines, Server-Sent Events (SSE), Web Audio API Synthesis, PWA Service Workers
- **Storage, Infra & Security:** Cloud Firestore, Firebase Auth, SQLite, Vercel Serverless, GitHub Actions, HMAC-SHA256 & Hash-Chain Audit Verification, SSRF & RBAC Defense

---

## Featured Systems

### 1. [FreeDot Linux](https://github.com/ItzSaurav/freedot-linux)
**Custom C++20 PID 1 init supervisor, userspace ecosystem, and minimal bootable Linux distribution.**
- **Supervisor Core:** Custom PID 1 init supervisor replacing SysV/systemd, executing virtual filesystem mounts (`/proc`, `/sys`, `/dev`, `/dev/pts`, `/run`), network socket `ioctl(SIOCSIFADDR)` interface bring-up (`lo`, `eth0`), and asynchronous `SIGCHLD` zombie process reaping.
- **Dependency Ordering:** Declarative unit file parser (`/etc/freedot.d/`) executing Directed Acyclic Graph (DAG) topological sort for strict startup sequencing.
- **Daemon IPC:** Bidirectional UNIX domain socket IPC server (`/run/freedot.sock`) with a dedicated `freedotctl` command-line utility for runtime daemon queries and lifecycle signals.
- **Minimal Footprint & Recognition:** Boots upstream Linux LTS kernel (`bzImage`) into a custom 3.9 MB `initramfs` cpio rootfs in QEMU/KVM; selected for the [XERJ Corpus Hub](https://github.com/xerj-org/xerj) as a worked reference implementation for minimal C++20 Linux PID 1 init supervisors.
- **Status:** [![CI](https://github.com/ItzSaurav/freedot-linux/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzSaurav/freedot-linux) | [Repository](https://github.com/ItzSaurav/freedot-linux)

### 2. [Sahaay & Seva Vaani (GHACK)](https://github.com/ItzSaurav/GHACK)
**Multilingual civic voice-first welfare scheme discovery portal and C++20 conversational AI voicebot.**
- **C++20 Voice Backend (`backend_cpp/`):** High-throughput HTTP service built with `cpp-httplib`, `nlohmann/json`, `libcurl`, and `OpenSSL`, featuring automatic Unicode/lexical language detection across English, Hindi, Gujarati, and Marathi with zero manual selectors.
- **Speech & LLM Pipeline:** Integrates Groq Whisper (`whisper-large-v3`), Groq LLaMA 3.3 (`llama-3.3-70b-versatile`), and Sarvam AI (`bulbul:v3`, `saaras:v3`) alongside a server-side Edge-TTS neural audio cache (`/api/tts`) and deterministic offline fallback.
- **Civic Intelligence & Document OCR:** Slot-based `check_scheme_eligibility` tool gating across 10 Indic languages, Web Audio API VAD auto-end detection, and multimodal Indian ID OCR (Aadhaar/PAN/Ration/Voter ID) with automatic UIDAI 8-digit privacy masking.
- **Status:** [Repository](https://github.com/ItzSaurav/GHACK)

### 3. [Finora](https://github.com/ItzSaurav/Finora)
**Retail fintech, counter POS, and predictive inventory intelligence platform for neighborhood merchants.**
- **Counter POS & Zero-Overhead Audio:** High-speed checkout (`F2` shortcut) supporting Cash, UPI, and customer Khata credit settlements with Web Audio API synthetic barcode oscillators.
- **Inventory & Credit Intelligence:** Real-time stock threshold monitoring, expiry alerts, margin analytics, digital Khata risk scoring with WhatsApp payment reminders, and distributor UPI QR invoice settlement.
- **AI Business Copilot:** Restock guidance, seasonal demand insights, and dead-stock bundling powered by Gemini Flash in a React 19, TypeScript, Vite, and Tailwind CSS v4 interface.
- **Status:** [Live Demo](https://itzsaurav.github.io/Finora/) | [Repository](https://github.com/ItzSaurav/Finora)

### 4. [APNA Criminal Network Analysis (SIH 26189)](https://sih-criminal-network-analysis.vercel.app)
**AI-powered criminal network analysis workstation built for Smart India Hackathon Problem Statement 26189.**
- **Graph Science & Extraction:** Converts raw FIR narratives into interactive Vis-Network knowledge graphs via Cactus Needle 2 entity/relation extraction and NetworkX centrality metrics (degree, betweenness, PageRank).
- **Investigator Workflow:** Statutory BNS/NDPS/Arms Act FIR presets, vector SVG node badges, node status tagging, evidence/note threads, and multi-officer case sharing.
- **Deployment:** FastAPI Serverless Python backend with self-healing environment bootstrap deployed live on Vercel.
- **Status:** [Live Demo](https://sih-criminal-network-analysis.vercel.app) *(Private Hackathon Repository)*

### 5. [CB-Watch](https://github.com/ItzSaurav/CB-watch)
**Touchless Rubik's Cube timer utility driven by real-time computer vision heuristics.**
- **Gesture Pipeline:** Google MediaPipe `HandLandmarker` tracking 21 3D landmarks per hand at low inference latency.
- **Spatial Geometry:** Euclidean distance vectors comparing fingertip-to-wrist against knuckle-to-wrist ratios with a 30% margin threshold across primary digits for posture detection.
- **State Filtering & Color Verification:** Temporal trajectory state machine requiring 4 directional inflection reversals to reject spurious motions, paired with HSV ROI segmentation for solved-face verification.
- **Status:** [![CI](https://github.com/ItzSaurav/CB-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzSaurav/CB-watch) | [Repository](https://github.com/ItzSaurav/CB-watch)

### 6. [RainVision](https://github.com/ItzSaurav/rainvision)
**AI-assisted monsoon navigation platform providing real-time flood hazard awareness.**
- **Navigation Engine:** Street-grid vector snapping and turn-by-turn routing via Open Source Routing Machine (OSRM) integrated with React-Leaflet and CartoDB Dark Matter tiles.
- **Telemetry & GPS:** Dynamic GPS auto-centering navigation loop maintaining map tracking and rerouting around active flooding sectors.
- **Architecture:** Next.js 16 (App Router), TypeScript, Tailwind CSS, and Progressive Web App service workers.
- **Status:** [Repository](https://github.com/ItzSaurav/rainvision)

---

## Other Projects & Experiments

| Project | Description | Tech Stack | Status & Links |
| :--- | :--- | :--- | :--- |
| [**VI Voice Assistant**](https://github.com/ItzSaurav/VI) | Hybrid voice assistant with Cactus Needle 2 local router, safety whitelist, and native Android (API 34) client. | Python, Cactus Needle 2, Kotlin, Groq API | [GitHub](https://github.com/ItzSaurav/VI) |
| [**AI Tools Newsletter**](https://github.com/ItzSaurav/ai-tools-newsletter) | Automated multi-source aggregation, ranking, and LLM curation newsletter pipeline via GitHub Actions. | Python, LLM APIs, GitHub Actions, HTML | [GitHub](https://github.com/ItzSaurav/ai-tools-newsletter) |
| [**StudyForge**](https://github.com/ItzSaurav/studyforge) | Gamified productivity web app with XP progression, levels, and streak tracking. | JavaScript, HTML5, CSS3, Firebase | [![CI](https://github.com/ItzSaurav/studyforge/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzSaurav/studyforge) \| [Live Demo](https://studyforge-pearl.vercel.app/) \| [GitHub](https://github.com/ItzSaurav/studyforge) |
| [**FoodShare**](https://github.com/ItzSaurav/FoodShare) | Community food-sharing progressive web app with fine-grained Cloud Firestore security rules. | JavaScript, Node.js, Firebase Auth, Firestore | [Live Demo](https://idp-blush.vercel.app/) \| [GitHub](https://github.com/ItzSaurav/FoodShare) |
| [**Assignmate**](https://github.com/ItzSaurav/Assignmate-) | Peer-to-peer academic tutoring platform with course tasks and role-based access. | Python, Flask, SQLite | [GitHub](https://github.com/ItzSaurav/Assignmate-) |
| [**Neon Nexus Engine**](https://github.com/ItzSaurav/pygame-rpg-engine) | 2D top-down action RPG prototype exploring game loops, Perlin noise terrain, and tile map rendering. | Python, Pygame | [GitHub](https://github.com/ItzSaurav/pygame-rpg-engine) |

---

## Open Source Contributions

| Repository | Contribution / Scope | Status | Pull Request |
| :--- | :--- | :--- | :--- |
| [**keel**](https://github.com/jjssmyhaks-dev/keel) | Audit hash-chain genesis verification, HMAC-SHA256 link tokens, 275-test anti-breach & connector audit suite, status API caching | In Review | [PR #1](https://github.com/jjssmyhaks-dev/keel/pull/1) |
| [**CONTINUUM**](https://github.com/Under-Research-Labs/CONTINUUM) | Removed unreferenced duplicate memory governance guide | Merged | [PR #634](https://github.com/Under-Research-Labs/CONTINUUM/pull/634) |
| [**rocketmq-rust**](https://github.com/mxsm/rocketmq-rust) | Added Apache 2.0 license compliance headers to transport modules | Merged | [PR #10075](https://github.com/mxsm/rocketmq-rust/pull/10075) |
| [**lark**](https://github.com/lark-parser/lark) | Modernized SPPF parse tree documentation to Bootstrap 5 components | In Review | [PR #1638](https://github.com/lark-parser/lark/pull/1638) |
| [**py-harness**](https://github.com/YauhenBichel/py-harness) | Project site documentation and GitHub Pages deployment guide | Merged | [PR #76](https://github.com/YauhenBichel/py-harness/pull/76) |
| [**composable-data-stack**](https://github.com/RonaldHensbergen/composable-data-stack) | Documented ifNonempty conditional interpolation semantics | Merged | [PR #560](https://github.com/RonaldHensbergen/composable-data-stack/pull/560) |
| [**vscode-agent-bell**](https://github.com/chahe-dridi/vscode-agent-bell) | Extension volume settings and Windows WAV audio scaling behavior | Merged | [PR #4](https://github.com/chahe-dridi/vscode-agent-bell/pull/4) |
| [**kana-dojo**](https://github.com/lingdojo/kana-dojo) | Japanese video game dialogue dataset (Yakuza: Like a Dragon) | Merged | [PR #29819](https://github.com/lingdojo/kana-dojo/pull/29819) |
| [**30-Days-30-Python-Projects**](https://github.com/Coding-Moves/30-Days-30-Python-Projects-Beginner-Contributions-Only) | Day-05 secure CLI password generator in Python | Merged | [PR #3](https://github.com/Coding-Moves/30-Days-30-Python-Projects-Beginner-Contributions-Only/pull/3) |
| [**first-contributions**](https://github.com/firstcontributions/first-contributions) | Profile onboarding and contributor roster registration | Merged | [PR #124462](https://github.com/firstcontributions/first-contributions/pull/124462) |

---

## Experience

**AI Research Intern** — Sunny Side Up *(May 2025 – Jun 2025)*  
- Evaluated and benchmarked 50+ AI APIs and open-source models for latency, throughput, and integration feasibility across media processing pipelines.
- Designed automation routines and API connector prototypes for content generation and layout validation workflows.

---

## Contact & Dispatch

- **Location:** Bangalore, India (`Asia/Kolkata` / IST)
- **Portfolio:** [itzsaurav.github.io](https://itzsaurav.github.io/)
- **Email:** [sauravmishra9045@gmail.com](mailto:sauravmishra9045@gmail.com)
- **LinkedIn:** [linkedin.com/in/saurav-mishra-812259364](https://linkedin.com/in/saurav-mishra-812259364)
- **Resume:** [Saurav_Mishra_Resume.pdf](https://itzsaurav.github.io/Saurav_Mishra_Resume.pdf)
