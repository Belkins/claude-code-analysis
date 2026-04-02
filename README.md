# Claude Code — Source Analysis & Rust Rewrite

<p align="center">
  <img src="assets/clawd-hero.jpeg" alt="Claw" width="300" />
</p>

<p align="center">
  <strong>A cleanroom Rust rewrite + deep analysis of the exposed Claude Code harness</strong>
</p>

> [!NOTE]
> **:mag: Want the full story?** Read the **[Deep Dive: Secret Features Analysis](DEEP-DIVE.md)** — a comprehensive, visual breakdown of every headline feature (BUDDYBUDDY, KAIROS, ULTRAPLAN, Coordinator Mode, UDS Inbox) with architecture diagrams, code traces, and honest verdicts on what's real vs vaporware.

---

## Feature Status Dashboard

| Feature | Status | What It Is |
|:--------|:------:|:-----------|
| :green_circle: **ULTRAPLAN** | Real | Deep execution planning with full tool access |
| :green_circle: **Sub-Agents** | Real | Thread-based agent spawning with manifest tracking |
| :green_circle: **Teleport** | Real | ripgrep-powered symbol/file navigation |
| :yellow_circle: **Hook Pipeline** | Coded, Not Wired | PreToolUse/PostToolUse — implemented but not called |
| :orange_circle: **KAIROS** | Config Stub | `autoMemoryEnabled` + `autoDreamEnabled` — zero logic |
| :red_circle: **Coordinator** | Archived | 1 TS module, not ported |
| :red_circle: **BUDDYBUDDY** | Archived | 6 React components, probably April Fools |
| :red_circle: **BRIDGE** | Archived | 31 TS modules for IDE communication |
| :skull: **UDS Inbox** | Never Existed | Zero references in entire codebase |

> :point_right: **[Full analysis with architecture diagrams, code walkthroughs, and ASCII art](DEEP-DIVE.md)**

---

## Rust Port

The Rust workspace under `rust/` is the current systems-language port of the project.

It currently includes:

- `crates/api-client` — API client with provider abstraction, OAuth, and streaming support
- `crates/runtime` — session state, compaction, MCP orchestration, prompt construction
- `crates/tools` — tool manifest definitions and execution framework
- `crates/commands` — slash commands, skills discovery, and config inspection
- `crates/plugins` — plugin model, hook pipeline, and bundled plugins
- `crates/compat-harness` — compatibility layer for upstream editor integration
- `crates/claw-cli` — interactive REPL, markdown rendering, and project bootstrap/init flows

Run the Rust build:

```bash
cd rust
cargo build --release
```

### Architecture Overview

```mermaid
graph LR
    subgraph CLI["claw-cli"]
        REPL[REPL + Slash Commands]
    end
    subgraph RT["runtime"]
        CONV[Conversation Loop]
        MCP[MCP Client]
        CFG[Config + Hooks]
    end
    subgraph EX["tools"]
        AGENT[Agent Spawner]
        TOOLS[18 Built-in Tools]
    end
    subgraph API["api"]
        CLIENT[Anthropic Client]
        SSE[SSE Streaming]
    end
    REPL --> CONV
    CONV --> TOOLS
    CONV --> CLIENT
    CONV --> AGENT
    CONV --> MCP
    CLIENT --> SSE
```

## Backstory

At 4 AM on March 31, 2026, I woke up to my phone blowing up with notifications. The Claw Code source had been exposed, and the entire dev community was in a frenzy. My girlfriend in Korea was genuinely worried I might face legal action from the original authors just for having the code on my machine — so I did what any engineer would do under pressure: I sat down, ported the core features to Python from scratch, and pushed it before the sun came up.

The whole thing was orchestrated end-to-end using [oh-my-codex (OmX)](https://github.com/Yeachan-Heo/oh-my-codex) by [@bellman_ych](https://x.com/bellman_ych) — a workflow layer built on top of OpenAI's Codex ([@OpenAIDevs](https://x.com/OpenAIDevs)). I used `$team` mode for parallel code review and `$ralph` mode for persistent execution loops with architect-level verification. The entire porting session — from reading the original harness structure to producing a working Python tree with tests — was driven through OmX orchestration.

The result is a clean-room Python rewrite that captures the architectural patterns of Claw Code's agent harness without copying any proprietary source. I'm now actively collaborating with [@bellman_ych](https://x.com/bellman_ych) — the creator of OmX himself — to push this further. The basic Python foundation is already in place and functional, but we're just getting started. **Stay tuned — a much more capable version is on the way.**

The Rust port was built separately using [oh-my-opencode (OMO)](https://github.com/code-yeongyu/oh-my-opencode) by [@q_yeon_gyu_kim](https://x.com/q_yeon_gyu_kim) ([@code-yeongyu](https://github.com/code-yeongyu)), which orchestrates [opencode](https://opencode.ai) agents. **The scaffolding and architecture direction were established with [oh-my-codex (OmX)](https://github.com/Yeachan-Heo/oh-my-codex),** and the **Sisyphus** agent then handled implementation work across the API client, runtime engine, CLI, plugin system, MCP integration, and the cleanroom pass in `ultrawork` mode.

https://github.com/instructkr/claw-code

![Tweet screenshot](assets/tweet-screenshot.png)

## The Creators Featured in Wall Street Journal For Avid Claw Code Fans

I've been deeply interested in **harness engineering** — studying how agent systems wire tools, orchestrate tasks, and manage runtime context. This isn't a sudden thing. The Wall Street Journal featured my work earlier this month, documenting how I've been one of the most active power users exploring these systems:

> AI startup worker Sigrid Jin, who attended the Seoul dinner, single-handedly used 25 billion of Claw Code tokens last year. At the time, usage limits were looser, allowing early enthusiasts to reach tens of billions of tokens at a very low cost.
>
> Despite his countless hours with Claw Code, Jin isn't faithful to any one AI lab. The tools available have different strengths and weaknesses, he said. Codex is better at reasoning, while Claw Code generates cleaner, more shareable code.
>
> Jin flew to San Francisco in February for Claw Code's first birthday party, where attendees waited in line to compare notes with Cherny. The crowd included a practicing cardiologist from Belgium who had built an app to help patients navigate care, and a California lawyer who made a tool for automating building permit approvals using Claw Code.
>
> "It was basically like a sharing party," Jin said. "There were lawyers, there were doctors, there were dentists. They did not have software engineering backgrounds."
>
> — *The Wall Street Journal*, March 21, 2026, [*"The Trillion Dollar Race to Automate Our Entire Lives"*](https://lnkd.in/gs9td3qd)

![WSJ Feature](assets/wsj-feature.png)

---

## Porting Status

The main source tree is now Python-first.

- `src/` contains the active Python porting workspace
- `tests/` verifies the current Python workspace
- the exposed snapshot is no longer part of the tracked repository state

The current Python workspace is not yet a complete one-to-one replacement for the original system, but the primary implementation surface is now Python.

## Why this rewrite exists

I originally studied the exposed codebase to understand its harness, tool wiring, and agent workflow. After spending more time with the legal and ethical questions—and after reading the essay linked below—I did not want the exposed snapshot itself to remain the main tracked source tree.

This repository now focuses on Python porting work instead.

## Repository Layout

```text
.
├── DEEP-DIVE.md                        # Full feature analysis (start here!)
├── PARITY.md                           # Gap analysis vs original TypeScript
├── CLAW.md                             # Harness-specific guidance
├── rust/                               # Rust port (~20K lines, 9 crates)
│   ├── crates/api/                     #   API client + OAuth + SSE streaming
│   ├── crates/runtime/                 #   Session, conversation loop, MCP, hooks
│   ├── crates/claw-cli/                #   Interactive REPL + slash commands
│   ├── crates/tools/                   #   18 tool specs + agent spawning
│   ├── crates/commands/                #   Slash command registry
│   ├── crates/plugins/                 #   Plugin model + hook pipeline
│   ├── crates/server/                  #   HTTP/SSE server (axum)
│   ├── crates/lsp/                     #   LSP client integration
│   └── crates/compat-harness/          #   Upstream TS manifest extraction
├── src/                                # Python reference layer + metadata
│   ├── reference_data/                 #   29 subsystem JSON snapshots
│   │   ├── subsystems/                 #   buddy.json, coordinator.json, etc.
│   │   ├── commands_snapshot.json       #   207 archived command entries
│   │   └── archive_surface_snapshot.json#  1,902 TS file inventory
│   ├── buddy/                          #   BUDDYBUDDY placeholder
│   ├── coordinator/                    #   Coordinator placeholder
│   ├── bridge/                         #   Bridge placeholder
│   └── ... (29 subsystem packages)     #   Snapshot references
├── tests/                              # Python verification
├── assets/                             # Screenshots + images
└── 2026-03-09-is-legal-the-same-as-legitimate-ai-reimplementation-and-the-erosion-of-copyleft.md
```

## Python Workspace Overview

The new Python `src/` tree currently provides:

- **`port_manifest.py`** — summarizes the current Python workspace structure
- **`models.py`** — dataclasses for subsystems, modules, and backlog state
- **`commands.py`** — Python-side command port metadata
- **`tools.py`** — Python-side tool port metadata
- **`query_engine.py`** — renders a Python porting summary from the active workspace
- **`main.py`** — a CLI entrypoint for manifest and summary output

## Quickstart

Render the Python porting summary:

```bash
python3 -m src.main summary
```

Print the current Python workspace manifest:

```bash
python3 -m src.main manifest
```

List the current Python modules:

```bash
python3 -m src.main subsystems --limit 16
```

Run verification:

```bash
python3 -m unittest discover -s tests -v
```

Run the parity audit against the local ignored archive (when present):

```bash
python3 -m src.main parity-audit
```

Inspect mirrored command/tool inventories:

```bash
python3 -m src.main commands --limit 10
python3 -m src.main tools --limit 10
```

## Current Parity Checkpoint

The port now mirrors the archived root-entry file surface, top-level subsystem names, and command/tool inventories much more closely than before. However, it is **not yet** a full runtime-equivalent replacement for the original TypeScript system; the Python tree still contains fewer executable runtime slices than the archived source.

## Built with `oh-my-codex` and `oh-my-opencode`

This repository's porting, cleanroom hardening, and verification workflow was AI-assisted with Yeachan Heo's tooling stack, with **oh-my-codex (OmX)** as the primary scaffolding and orchestration layer.

- [**oh-my-codex (OmX)**](https://github.com/Yeachan-Heo/oh-my-codex) — main branch credit: primary scaffolding, orchestration, and core porting workflow
- [**oh-my-opencode (OmO)**](https://github.com/instructkr/oh-my-opencode) — implementation acceleration, cleanup passes, and verification support

Key workflow patterns used during the port:

- **`$team` mode:** coordinated parallel review and architectural feedback
- **`$ralph` mode:** persistent execution, verification, and completion discipline
- **Cleanroom passes:** naming/branding cleanup, QA, and release validation across the Rust workspace
- **Manual and live validation:** build, test, manual QA, and real API-path verification before publish

### OmX workflow screenshots

![OmX workflow screenshot 1](assets/omx/omx-readme-review-1.png)

*Ralph/team orchestration view while the README and essay context were being reviewed in terminal panes.*

![OmX workflow screenshot 2](assets/omx/omx-readme-review-2.png)

*Split-pane review and verification flow during the final README wording pass.*

## About the Author

This analysis and rewrite is maintained by **Vladyslav Podoliako** — entrepreneur, AI builder, and founder of multiple tech companies.

<p align="center">
  <a href="https://vladyslavpodoliako.com/"><img src="https://img.shields.io/badge/Website-vladyslavpodoliako.com-000?style=for-the-badge&logo=safari&logoColor=white" alt="Website" /></a>
  <a href="https://www.vladsnewsletter.com/"><img src="https://img.shields.io/badge/Newsletter-Vlad's%20Newsletter-FF6719?style=for-the-badge&logo=substack&logoColor=white" alt="Newsletter" /></a>
  <a href="https://t.me/belkinsmain"><img src="https://img.shields.io/badge/Telegram-@belkinsmain-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
</p>

### Products & Companies

| Product | What It Does |
|:--------|:-------------|
| [**Belkins.io**](https://belkins.io/) | B2B lead generation & appointment setting agency |
| [**Folderly**](https://folderly.com/) | Email deliverability platform — land in inbox, not spam |
| [**Meetrick.ai**](https://meetrick.ai/) | AI-powered meeting intelligence |
| [**LinguaLive.ai**](https://lingualive.ai/) | AI conversation partner for language practice |

### Stay Connected

- **Personal site:** [vladyslavpodoliako.com](https://vladyslavpodoliako.com/)
- **Newsletter:** [vladsnewsletter.com](https://www.vladsnewsletter.com/) — weekly insights on AI, entrepreneurship, and building products
- **Telegram:** [@belkinsmain](https://t.me/belkinsmain) — join the discussion group for AI builders and harness engineering enthusiasts

---

## Ownership / Affiliation Disclaimer

- This repository does **not** claim ownership of the original Claw Code source material.
- This repository is **not affiliated with, endorsed by, or maintained by the original authors**.
