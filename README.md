![grok-kit — The mechanic's field kit for AI-agent environments](assets/grok-kit-readme-banner.png)

# grok-kit

**Export. Clean. Coordinate. Ship.**

Running AI agents across real machines gets messy fast—exports drop context, memory bloats past limits, shared folders turn into overwrite chaos, generated decks fail PowerPoint validation, and local voice/video pipelines need deterministic QA. **`grok-kit`** is an independent, open-source community toolkit for Grok Bot operators who want to own, maintain, and extend what their agents build.

*Independent open-source project; not affiliated with or endorsed by SpaceX Super Intelligence (SpaceXSI).*

## The Suite

### Core Agent Operations

| Tool | Purpose | License |
| --- | --- | --- |
| [**`botmove-export`**](https://github.com/fnewbrough2/botmove-export) | Portable bot & team export/import utility — move a Grok Bot's memory, persona, routines, and skills into a fresh bot. | MIT |
| [**`memfix`**](https://github.com/fnewbrough2/memfix) | Memory hygiene, linting, capture ledger, split helper, and 500-character guardrails for Grok Bot. | MIT |
| [**`agent-archive-protocol`**](https://github.com/fnewbrough2/agent-archive-protocol) | Verified local archive handoff, catalog locking, and cross-environment workstream exchange protocol for AI agents. | MIT |

### Media, Messaging & Deliverables

| Tool | Purpose | Latest | License |
| --- | --- | --- | --- |
| [**`lipsync-qa`**](https://github.com/fnewbrough2/lipsync-qa) | Model-agnostic CLI for audio-video lip-sync alignment, unvoiced-span gating, and post-render QA (with end-to-end 12 GB GPU `InfiniteTalk` V2V showcase). | [`v0.2.1`](https://github.com/fnewbrough2/lipsync-qa/releases/tag/v0.2.1) | Apache-2.0 |
| [**`zonos3-longform`**](https://github.com/fnewbrough2/zonos3-longform) | Standalone `ZONOS3-Mini` long-form TTS wrapper with auto-chunking, dynamic `--max`, pronunciation lexicons, and `steer.gguf` control. | `main` | MIT |
| [**`android-sms-gateway-grokbot`**](https://github.com/fnewbrough2/android-sms-gateway-grokbot) | Android 17 SMS, MMS & RCS Gateway for Grok Bot — direct HMAC-SHA256 webhooks, encrypted `.gbconfig` bot directory, Python MCP server, and zero-VPN two-way messaging. | [`v1.2.0`](https://github.com/fnewbrough2/android-sms-gateway-grokbot/releases/tag/v1.2.0) | Apache-2.0 |
| [**`grokbot-pptx-repair`**](https://github.com/fnewbrough2/grokbot-pptx-repair) | Pre-delivery PowerPoint (`.pptx`) OOXML validator, repair kit, and Grok Bot skill for AI-generated decks. | `main` | MIT |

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

### 4. `lipsync-qa`
**Model-agnostic lip-sync alignment, audio gating, and post-render QA** — [github.com/fnewbrough2/lipsync-qa](https://github.com/fnewbrough2/lipsync-qa)

Audit any talking-head or video-to-video lip-sync renderer (`InfiniteTalk`, `EchoMimicV3`, ComfyUI, cloud generators) with Whisper word alignment, input-side unvoiced-span audio gating, MediaPipe inner-lip MAR + bilabial closure + upper-face prosody scoring, contact sheets, and zero-smear nearest-frame `warp-align`. Includes the [`v0.2.1` Santa InfiniteTalk V2V showcase](https://github.com/fnewbrough2/lipsync-qa/blob/main/examples/santa-infinitetalk-v2v/README.md).

### 5. `zonos3-longform`
**Long-form local CPU TTS wrapper for `ZONOS3-Mini`** — [github.com/fnewbrough2/zonos3-longform](https://github.com/fnewbrough2/zonos3-longform)

Generate consistent, natural multi-sentence voiceovers locally on CPU with automatic sentence chunking, dynamic `--max` token budgets, custom pronunciation lexicons, and `steer.gguf` expressive delivery controls.

### 6. `android-sms-gateway-grokbot`
**Android 17 SMS, MMS & RCS Gateway for Grok Bot** — [github.com/fnewbrough2/android-sms-gateway-grokbot](https://github.com/fnewbrough2/android-sms-gateway-grokbot)

Connect a personal Android phone directly to a Grok Bot team with HMAC-SHA256 signed webhooks, on-device contact/group routing filters, passphrase-encrypted `.gbconfig.enc` multi-bot directory import, RCS/MMS direct reply, and a built-in Python MCP server.

### 7. `grokbot-pptx-repair`
**Pre-delivery `.pptx` OOXML validator & repair kit** — [github.com/fnewbrough2/grokbot-pptx-repair](https://github.com/fnewbrough2/grokbot-pptx-repair)

Catch and fix the XML, relationship, content-type, and slide-layout issues that make PowerPoint pop up a repair dialog on AI-generated `.pptx` decks before they ever reach an audience.

---

## How They Fit Together

```mermaid
flowchart LR
    A[Active Grok Bot] -->|Keep facts clean & <=500 chars| B[memfix]
    B -->|Export / migrate full bot| C[botmove-export]
    A -->|Share deliverables & workstreams| D[agent-archive-protocol]
    A -->|Two-way SMS / MMS / RCS| E[android-sms-gateway-grokbot]
    A -->|Validate & repair .pptx decks| F[grokbot-pptx-repair]
    A -->|Long-form local TTS| G[zonos3-longform]
    G -->|Post-render lip-sync QA| H[lipsync-qa]
```

## Quick Start

Each utility lives in its own standalone repository with its own README, scripts, and tests:

- **Export or migrate a bot:** [`fnewbrough2/botmove-export`](https://github.com/fnewbrough2/botmove-export#readme)
- **Lint and split memory facts:** [`fnewbrough2/memfix`](https://github.com/fnewbrough2/memfix#readme)
- **Set up verified archive handoffs:** [`fnewbrough2/agent-archive-protocol`](https://github.com/fnewbrough2/agent-archive-protocol#readme)
- **Audit & align lip-sync video renders:** [`fnewbrough2/lipsync-qa`](https://github.com/fnewbrough2/lipsync-qa#readme)
- **Synthesize long-form local TTS:** [`fnewbrough2/zonos3-longform`](https://github.com/fnewbrough2/zonos3-longform#readme)
- **Bridge Android 17 SMS/MMS/RCS to Grok Bot:** [`fnewbrough2/android-sms-gateway-grokbot`](https://github.com/fnewbrough2/android-sms-gateway-grokbot#readme)
- **Validate and repair PowerPoint decks:** [`fnewbrough2/grokbot-pptx-repair`](https://github.com/fnewbrough2/grokbot-pptx-repair#readme)

## License

MIT — see [LICENSE](./LICENSE). Individual suite repositories carry their own open-source licenses as noted in the table above.
