![grok-kit — The mechanic's field kit for AI-agent environments](assets/grok-kit-readme-banner.png)

# grok-kit

**Export. Clean. Coordinate.**

Running AI agents across real machines gets messy fast—exports drop context, memory bloats past limits, and shared folders turn into overwrite chaos. **`grok-kit`** is an independent, MIT-licensed community toolkit for Grok Bot operators who want to own, maintain, and move what their agents build. It brings three focused, zero-dependency utilities under one roof: **`botmove-export`** for portable bot and team migration, **`memfix`** for clean, truncation-safe memory hygiene, and **`agent-archive-protocol`** for checksum-verified, lock-safe handoffs across separate environments.

*Independent open-source project; not affiliated with or endorsed by xAI.*

## The Suite

| Tool | Purpose | License |
| --- | --- | --- |
| [**`botmove-export`**](https://github.com/fnewbrough2/botmove-export) | Portable bot & team export/import utility — move a Grok Bot's memory, persona, routines, and skills into a fresh bot. | MIT |
| [**`memfix`**](https://github.com/fnewbrough2/memfix) | Memory hygiene, linting, capture ledger, split helper, and 500-character guardrails for Grok Bot. | MIT |
| [**`agent-archive-protocol`**](https://github.com/fnewbrough2/agent-archive-protocol) | Verified local archive handoff, catalog locking, and cross-environment workstream exchange protocol for AI agents. | MIT |

---

### 1. `botmove-export`
**Portable bot & team export/import utility** — [github.com/fnewbrough2/botmove-export](https://github.com/fnewbrough2/botmove-export)

Package a Grok Bot's persona, durable memories, routines, and skills into a clean, reviewable export bundle and restore it cleanly into a fresh bot without merging personas or leaking secrets.

### 2. `memfix`
**Memory hygiene, linting, and 500-char guardrails** — [github.com/fnewbrough2/memfix](https://github.com/fnewbrough2/memfix)

Keep durable agent memory crisp and export-safe with a 500-character length gate, automated linter, capture ledger, and split helper so long facts are broken into self-contained entries instead of getting truncated.

### 3. `agent-archive-protocol`
**Verified local archive handoff & cross-environment workstream exchange** — [github.com/fnewbrough2/agent-archive-protocol](https://github.com/fnewbrough2/agent-archive-protocol)

Coordinate large work products and scoped workstream memory across separate AI-agent environments via a local archive root, with MD5/size manifest verification (Python & PowerShell), atomic catalog locking, and tombstone-aware workstream exchange.

---

## How They Fit Together

```mermaid
flowchart LR
    A[Active Grok Bot] -->|Keep facts clean & <=500 chars| B[memfix]
    B -->|Export / migrate full bot| C[botmove-export]
    A -->|Share deliverables & scoped workstreams| D[agent-archive-protocol]
    D -->|Verified handoff & catalog lock| E[Another Agent Environment]
    C -->|Restore cleanly| F[Fresh Grok Bot]
```

- **Day-to-day memory hygiene:** Run [`memfix`](https://github.com/fnewbrough2/memfix) to keep every saved memory fact self-contained and under the 500-character export boundary.
- **Cross-environment collaboration:** Use [`agent-archive-protocol`](https://github.com/fnewbrough2/agent-archive-protocol) to hand off deliverables and scoped workstream updates between separate agent environments with manifest verification and catalog locks.
- **Full bot migration or backup:** Use [`botmove-export`](https://github.com/fnewbrough2/botmove-export) to move an entire bot's memory, persona, routines, and skills into a fresh bot.

## Quick Start

Each utility lives in its own standalone repository with its own README, scripts, and tests:

- **Export or migrate a bot:** [`fnewbrough2/botmove-export`](https://github.com/fnewbrough2/botmove-export#readme)
- **Lint and split memory facts:** [`fnewbrough2/memfix`](https://github.com/fnewbrough2/memfix#readme)
- **Set up verified archive handoffs:** [`fnewbrough2/agent-archive-protocol`](https://github.com/fnewbrough2/agent-archive-protocol#readme)

## License

MIT — see [LICENSE](./LICENSE).
