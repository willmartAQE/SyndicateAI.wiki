# Installation & Building

## 1. Prebuilt Installers (Recommended)

Download native installers for **Windows** (`.exe`, `.msi`), **macOS Apple Silicon & Intel** (`.dmg`, `.pkg`), and **Linux** (`.rpm`, `.deb`, `.AppImage`) from **[GitHub Releases](https://github.com/willmartAQE/SyndicateAI/releases/latest)**.

Install **[Ollama](https://ollama.com/download)** and pull a recommended coding model:

```bash
ollama pull qwen2.5-coder:7b   # 16+ GB RAM / 8+ GB VRAM (or qwen3.5:4b for lighter setups & vision)
```

---

## 2. Quick CLI Setup (`npx`)

```bash
npx syndicate-ai
# or build native desktop bundle automatically:
npx syndicate-ai --build
```

---

## 3. Build from Source

Prerequisites: Git, **Node.js 20 or 22 LTS**, **Rust & Cargo** (`rustup`), and **Ollama** (+ platform WebView build tools: Xcode CLT on macOS, VS 2022 C++ Build Tools on Windows, WebKitGTK 4.1 on Linux).

```bash
git clone https://github.com/willmartAQE/SyndicateAI.git
cd SyndicateAI
npm run install:all

# Run in development
npm run tauri:dev

# Or build native bundle + Desktop shortcut
npm run install:desktop -- --build
```

---

## 4. Verification & Self-Hosting

```bash
npx tsc --noEmit
npm run build
(cd src-tauri && cargo test)
node server/test-task-routing.mjs
node server/test-swarm-and-auth.mjs
node server/test-e2e-encryption.mjs
node server/test-assembly-line.mjs
```

To self-host the coordination server: run `npm run dev:all` locally, or deploy `server/` using `server/Dockerfile` and `server/fly.toml` (`fly deploy --ha=false`).
