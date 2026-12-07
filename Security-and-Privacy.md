# Security & Privacy Model

Syndicate AI is engineered with verifiable privacy-by-design and local OS sandboxing:

---

## 1. Zero Personal Data Collection
- **No Accounts or PII**: No email addresses, logins, OS hostnames, cookies, or IP tracking.
- **Cryptographic Identity**: Every node derives a local **ECDSA P-256** keypair and signs `/register` challenges; per-node `authToken` secrets gate heartbeats and tasks.
- **End-to-End Encryption**: P2P and Swarm task prompts and streamed responses are encrypted end-to-end (**ECDH P-256 + HKDF-SHA256 + AES-256-GCM**) between requester and worker.
- **Minimal Coordinator State**: The coordinator stores only anonymous node IDs/aliases (`SYND-XXXX`), hardware specs, advertised model names, balances, and settlement totals.

## 2. Sandboxed Agent Filesystem & Terminal (`src-tauri/src/agent.rs`)
- **Path Jailing**: All Agent reads/writes/deletes are strictly confined to the active `project_root`. Parent traversal (`..`), absolute paths outside root, hallucinated paths (`relative/path/to/...`), and `.git` modifications are rejected.
- **Automatic Git Checkpoints**: Before any Agent edit run, Syndicate AI captures a Git checkpoint so `/undo` rolls back cleanly anytime.
- **Shell-Free Command Allowlist**: Terminal commands execute directly as binaries without invoking a shell (`bash`/`sh` disabled, blocking `;`, `&&`, `|`, `rm`, `curl`, etc.), allowing finite dev tools (`npm`, `node`, `cargo`, `python`, `pytest`, `git status/diff`, `tsc`).

## 3. SSRF-Protected External Reader (`src-tauri/src/external_links.rs`)
- Validates URLs and redirects strictly against loopback (`127.0.0.1`, `::1`), RFC1918 private subnets, CGNAT, and cloud metadata IPs (`169.254.169.254`).
