# SYND Credit Economy & Tiering

Every newly registered node receives **+2.0 SYND starter credits** to try remote routing and Swarm immediately. **Sharing Mode** starts active by default at launch so new nodes contribute and earn credits right away (and can be toggled off/on at any time).

---

## Hardware Tiers & Rates

| Tier | Hardware Threshold | Sharing Reward (Idle) | P2P Task Factor (`TF`) |
| :--- | :--- | :--- | :--- |
| **Tier S** | RAM `>= 64 GB` or VRAM `>= 24 GB` | `+3.00 SYND / min` | `0.50 SYND / s` |
| **Tier A** | RAM `>= 32 GB` or VRAM `>= 12 GB` | `+1.80 SYND / min` | `0.30 SYND / s` |
| **Tier B** | RAM `>= 16 GB` | `+0.60 SYND / min` | `0.10 SYND / s` |
| **Tier C** | Other configurations | `+0.30 SYND / min` | `0.05 SYND / s` |

---

## Direct P2P Settlement

When a task runs on another node:

```text
Cost = Executing Worker Task Factor (TF) × Seconds
```

- **100% P2P Transfer**: Credits move atomically inside SQLite (`db.sqlite`) directly from requester to executing worker.
- **No Partial Earnings on Drops**: If a remote worker fails or disconnects before completion, it receives **0 SYND**.
- **Idle Local Execution**: Running in **Local** mode (or on your own machine in **Auto** mode) always costs **0 SYND**.
