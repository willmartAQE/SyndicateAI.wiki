# Agent IDE Guide

Syndicate AI starts directly in **Scratchpad Chat** and switches into full **3-Panel Agent Mode** as soon as you open any local folder.

---

## Layout & Workspace Controls

- **Left Panel — Recursive Project Explorer**: Skips heavy build folders (`node_modules`, `.git`, `target`, `dist`), shows file/line totals, and highlights AI-touched files (**amber** while pending review, **green** once accepted).
- **Center Panel — Offline Monaco Editor & Diff Viewer**: Multi-tab closeable editor where AI edits stream live in real time, with side-by-side red/green Diff review (**Accept**, **Reject**, **Edit Manually**, **Accept All Commit**).
- **Right Panel — Agent Chat & Terminal**: Unified prompt box with routing controls, Deep Loop toggle, Semi-Auto / Full Auto execution mode, persistent per-project history, and free scrollback.

---

## Built-In Productivity Features

- **`Cmd+K` / `Ctrl+K` Inline Edit**: Select any code block in Monaco and apply surgical AI edits directly in place.
- **`@mentions` & `<10ms` Rust Search**: Type `@file`, `@git-diff`, `@terminal`, or `@rules` for keyboard autocomplete backed by Rust `search_in_files`.
- **Project Rules**: Automatically loads `.syndrules`, `AGENTS.md`, or `.cursorrules` from the project root.
- **Recursive GitHub & Web/API Reader**:
  - Paste any GitHub repo/file/issue URL or web docs URL, or mention named APIs/repos in natural language.
  - Uses GitHub Trees API recursively (reading key CSS, token, skill, and source files up to 24,000 chars) and SSRF-safe web search.
- **Agent Investigation & Verification Loop**:
  - Supports mid-task `SYND_READ`, `SYND_SEARCH`, and `SYND_FETCH` investigation tools before writing code.
  - Runs parallel CPU syntax validation + cross-file frontend integrity checks (missing local HTML assets, broken `#id` selectors, undeclared DOM variables, stub `fetch()` calls).
  - Runs a **Deep Loop Audit** pass when enabled (`Eco` / `Max`) to verify completeness against your original request.
- **Drag & Drop + Vision**: Drop files/images or paste from clipboard (`Ctrl/Cmd+V`) with automatic vision model routing.
- **Slash Commands**: `/open`, `/read <path>`, `/run <cmd>`, `/undo`, `/commit`, `/context`, `/debug`.
- **Debug Console (`Cmd+Shift+D` / `Ctrl+Shift+D`)**: Live runtime/IPC/terminal logs with JSON export and 1-click AI fix.
