# Architecture & Distributed Swarm

Syndicate AI routes inference across **4 selectable modes**:

| Mode | Where It Runs | Cost | Use Case |
| :--- | :--- | :--- | :--- |
| **Local** | Your local Ollama instance | `0 SYND` | Total offline privacy |
| **Auto** | Local when ready; remote `best-fit` when missing or large/vision | `0` or `TF × s` | Everyday hybrid workflow |
| **Network (Net)** | Single fastest capable online peer | `TF × s` | Heavy tasks offloaded from weak hardware |
| **Swarm** | Parallel multi-worker Assembly Line | Sum of branch `TF × s` | Modular multi-component prompts |

---

## 3-Stage Distributed Assembly Line

Instead of sending an entire codebase to one stranger's machine, Swarm runs a 3-stage factory:

1. **Stage 1 — Local Foreman & Contract (`0 SYND`)**:
   - Generates a unique Task Hash (`#a1b2c3d4`), defines a compact **Shared Contract** (interfaces, types, routes), and splits the prompt into 2–5 isolated micro-tasks.
2. **Stage 2 — E2E Encrypted Workers + Failover**:
   - Each micro-task is sealed client-side with ephemeral **ECDH P-256 + HKDF-SHA256 + AES-256-GCM** so the coordinator only relays ciphertext.
   - Fast GPU pools filter out slow/unreachable stragglers; if a worker drops, the task auto-reassigns and the dropped node earns `0 SYND`.
3. **Stage 3 — Local Reassembly (`0 SYND`)**:
   - Completed parts return tagged by micro-task hash (`#a1b2c3d4-1`, `-2`, ...) and are reassembled locally on your machine.

---

## Project Layout

```text
SyndicateAI/
├── src/            # React + TypeScript + Zustand UI, Monaco Editor, E2E crypto, Swarm client
├── src-tauri/      # Tauri v2 Rust backend (Ollama bridge, sandboxed FS/Git, hardware bench, link reader)
├── server/         # Node.js + Express + WebSocket + SQLite coordinator & integration tests
├── npm-cli/        # `npx syndicate-ai` installer package
└── scripts/        # Version bump, heap-safe bundler & multi-OS installer scripts
```
