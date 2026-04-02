# The Secret Features of Claude Code: A Deep Dive

> **What's real, what's a stub, and what might be an April Fools joke.**
>
> This document is an honest, code-backed analysis of every headline feature found in the
> exposed Claude Code source and its Rust rewrite. We traced every claim to actual source lines.
> Some features are real. Some are ghosts. One might be the most elaborate April Fools egg
> ever hidden in a production codebase.

---

## Quick Verdict Dashboard

| Feature | Status | Evidence |
|:--------|:------:|:---------|
| **ULTRAPLAN** | :green_circle: Real | `main.rs:1629` — working slash command with tool access |
| **Sub-Agent Spawning** | :green_circle: Real | `tools/lib.rs:1505` — thread-based, manifest tracking |
| **Teleport** | :green_circle: Real | `main.rs:1650` — ripgrep symbol navigation |
| **Hook Pipeline** | :yellow_circle: Partial | `hooks.rs` — fully coded, but not wired into conversation loop |
| **KAIROS (Dreams)** | :orange_circle: Config Stub | `tools/lib.rs:2650` — two boolean flags, zero execution logic |
| **Coordinator Mode** | :red_circle: Archived | 1 TS module + permission handlers, not ported to Rust |
| **BUDDYBUDDY Pet** | :red_circle: Archived | 6 TS React components, no CLI implementation |
| **BRIDGE (IDE Link)** | :red_circle: Archived | 31 TS modules, biggest unported subsystem |
| **UDS Inbox** | :skull: Not Found | Zero references in entire codebase |

---

## The Map

```
                            ╔═══════════════════════════════════╗
                            ║     CLAUDE CODE ARCHITECTURE      ║
                            ║        (Rust Rewrite)             ║
                            ╚═══════════════╦═══════════════════╝
                                            ║
                    ┌───────────────────────┬┴┬───────────────────────┐
                    │                       │ │                       │
            ┌───────▼────────┐    ┌─────────▼─▼────────┐    ┌───────▼────────┐
            │   claw-cli     │    │     runtime         │    │     api        │
            │  ┌───────────┐ │    │  ┌───────────────┐  │    │ ┌────────────┐ │
            │  │ REPL Loop │ │    │  │ Conversation  │  │    │ │ Anthropic  │ │
            │  │ /ultraplan│ │    │  │ Loop          │  │    │ │ API Client │ │
            │  │ /teleport │ │    │  │ Session State │  │    │ │ OAuth      │ │
            │  │ /bughunter│ │    │  │ MCP Client    │  │    │ │ SSE Stream │ │
            │  │ Markdown  │ │    │  │ Config        │  │    │ │ Providers  │ │
            │  │ Rendering │ │    │  │ ┌───────────┐ │  │    │ └────────────┘ │
            │  └───────────┘ │    │  │ │  Hooks    │ │  │    └────────────────┘
            └────────────────┘    │  │ │(NOT WIRED)│ │  │
                                  │  │ └───────────┘ │  │
                    ┌─────────────│──┤ Compaction    │  │─────────────┐
                    │             │  │ Prompt Build  │  │             │
            ┌───────▼────────┐   │  └───────────────┘  │    ┌───────▼────────┐
            │   commands     │   └──────────────────────┘    │    plugins     │
            │ ┌────────────┐ │                               │ ┌────────────┐ │
            │ │ /help      │ │                               │ │ Hook Events│ │
            │ │ /status    │ │           ┌──────────┐        │ │ Plugin     │ │
            │ │ /compact   │ │           │  tools   │        │ │ Registry   │ │
            │ │ /model     │ │           │┌────────┐│        │ │ Lifecycle  │ │
            │ │ /config    │ │           ││ Agent  ││        │ └────────────┘ │
            │ │ /memory    │ │           ││ Bash   ││        └────────────────┘
            │ │ /skills    │ │           ││ File   ││
            │ │ /agents    │ │           ││ Glob   ││   ┌────────────────────┐
            │ │ +120 more  │ │           ││ Grep   ││   │   compat-harness   │
            │ │ (archived) │ │           ││ Web    ││   │ TS manifest extract│
            │ └────────────┘ │           ││ Skill  ││   └────────────────────┘
            └────────────────┘           ││ Config ││
                                         ││ +more  ││   ┌────────────────────┐
                    ┌────────────┐        │└────────┘│   │     server         │
                    │    lsp     │        │ AGENT    │   │  HTTP/SSE (axum)   │
                    │ Diagnostics│        │ SPAWNING │   │  (infrastructure)  │
                    │ Symbols    │        │ ┌──────┐ │   └────────────────────┘
                    └────────────┘        │ │Thread│ │
                                         │ │Pool  │ │
                                         │ │.claw-│ │
                                         │ │agents│ │
                                         │ └──────┘ │
                                         └──────────┘

    ═══════════════════════════════════════════════════════════════════
    ARCHIVED / NOT PORTED (TypeScript snapshots only):
    ═══════════════════════════════════════════════════════════════════

    ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ BUDDY    │  │COORDINATR│  │ BRIDGE   │  │  VOICE   │  │   VIM    │
    │ 6 files  │  │ 1 file   │  │ 31 files │  │ 1 file   │  │ 5 files  │
    │ React UI │  │ swarm TS │  │ IDE link │  │ voice    │  │ motions  │
    │ sprites  │  │ workers  │  │ JWT auth │  │ mode     │  │ objects  │
    │ stats    │  │ XML msgs │  │ messaging│  │ enabled  │  │ operators│
    └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘
```

---

## How It All Fits Together

```mermaid
graph TB
    subgraph "User Layer"
        USER["Terminal / IDE"]
    end

    subgraph "CLI Layer (claw-cli)"
        REPL["Interactive REPL"]
        SLASH["Slash Commands"]
        RENDER["Markdown Renderer"]
        ARGS["Argument Parser"]
    end

    subgraph "Runtime Layer"
        CONV["Conversation Loop"]
        SESSION["Session State"]
        COMPACT["Compaction Engine"]
        CONFIG["Config System"]
        HOOKS["Hook Pipeline ⚠️"]
        MCP["MCP Client"]
        PROMPT["Prompt Builder"]
    end

    subgraph "Execution Layer"
        TOOLS["Tool Registry"]
        AGENT["Agent Spawner"]
        BASH_T["Bash Executor"]
        FILE_T["File Operations"]
        SEARCH["Glob / Grep"]
    end

    subgraph "API Layer"
        CLIENT["Anthropic API Client"]
        OAUTH["OAuth / Auth"]
        SSE["SSE Stream Parser"]
        PROVIDERS["Provider Abstraction"]
    end

    subgraph "Plugin Layer"
        PLUGIN_REG["Plugin Registry"]
        PLUGIN_HOOKS["Plugin Hooks"]
        PLUGIN_LIFE["Plugin Lifecycle"]
    end

    USER --> REPL
    REPL --> SLASH
    REPL --> CONV
    CONV --> TOOLS
    CONV --> CLIENT
    CONV --> SESSION
    CONV --> COMPACT
    CONV --> PROMPT
    CONV -.->|"NOT CALLED"| HOOKS
    TOOLS --> AGENT
    TOOLS --> BASH_T
    TOOLS --> FILE_T
    TOOLS --> SEARCH
    CLIENT --> SSE
    CLIENT --> OAUTH
    CLIENT --> PROVIDERS
    CONFIG --> HOOKS
    PLUGIN_REG --> PLUGIN_HOOKS
    PLUGIN_HOOKS -.->|"NOT WIRED"| CONV

    style HOOKS fill:#ff9800,stroke:#e65100,color:#000
    style PLUGIN_HOOKS fill:#ff9800,stroke:#e65100,color:#000
    style AGENT fill:#4caf50,stroke:#2e7d32,color:#fff
    style CONV fill:#2196f3,stroke:#1565c0,color:#fff
    style CLIENT fill:#2196f3,stroke:#1565c0,color:#fff
```

---

## The Request Lifecycle

```
    You type: /ultraplan "ship the auth feature"
         │
         ▼
    ┌─────────────────────────────────────────────────┐
    │  1. REPL parses input as slash command           │
    │     claw-cli/src/main.rs:1187                    │
    └─────────────────┬───────────────────────────────┘
                      │
                      ▼
    ┌─────────────────────────────────────────────────┐
    │  2. Dispatched to run_ultraplan()                │
    │     Constructs system prompt with task            │
    │     main.rs:1629-1646                            │
    └─────────────────┬───────────────────────────────┘
                      │
                      ▼
    ┌─────────────────────────────────────────────────┐
    │  3. run_internal_prompt_text_with_progress()     │
    │     Creates a sub-conversation with full tool    │
    │     access (grep, read, write, bash)             │
    │     Progress bar: "Planning... 12s elapsed"      │
    │     main.rs:1590-1610                            │
    └─────────────────┬───────────────────────────────┘
                      │
                      ▼
    ┌─────────────────────────────────────────────────┐
    │  4. ConversationRuntime.run_turn()               │
    │     Full agentic loop — Claude reads files,      │
    │     searches code, reasons about architecture    │
    │     runtime/src/conversation.rs                  │
    └─────────────────┬───────────────────────────────┘
                      │
                      ▼
    ┌─────────────────────────────────────────────────┐
    │  5. Plan printed to stdout                       │
    │     Goals → Risks → Steps → Verification         │
    │     → Rollback considerations                    │
    └─────────────────────────────────────────────────┘
```

---

## Feature Deep Dives

---

### :hatching_chick: BUDDYBUDDY — The AI Tamagotchi Pet

> *"A Tamagotchi-style AI pet that lives beside your prompt. 18 species (duck, axolotl, chonk...), rarity tiers, stats like CHAOS and SNARK."*

#### What the Hype Said

The internet went wild when people found references to a virtual pet system inside Claude Code. The rumors described:
- **18 species** including duck, axolotl, chonk, and more exotic creatures
- **Rarity tiers** (common, rare, legendary?)
- **Stats** like CHAOS and SNARK that evolve based on your coding behavior
- **A teaser drop date: April 1, 2026** (yes, really)

#### What's Actually in the Code

**Six TypeScript React files. That's it.**

```
src/buddy/
├── CompanionSprite.tsx      # React component for rendering the sprite
├── companion.ts             # Core companion logic
├── prompt.ts                # Prompt injection for buddy personality
├── sprites.ts               # Sprite definitions and assets
├── types.ts                 # TypeScript type definitions
└── useBuddyNotification.tsx # React hook for buddy notifications
```

The Python reference layer has a placeholder:

```python
# src/buddy/__init__.py
"""Python package placeholder for the archived `buddy` subsystem."""
ARCHIVE_NAME = "buddy"
MODULE_COUNT = 6
PORTING_NOTE = "Snapshot reference only; not ported to Rust."
```

The Rust codebase? **Zero references to buddy, companion, tamagotchi, species, chaos, or snark.**

#### The Verdict

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   STATUS: ARCHIVED / PROBABLE APRIL FOOLS   │
    │                                             │
    │   The "teaser drop" date of April 1, 2026   │
    │   is the most suspicious date in computing  │
    │   history. The entire Rust rewrite was also  │
    │   built on April 1. Coincidence? In this    │
    │   codebase, nothing is coincidence.          │
    │                                             │
    │   The 6 React components suggest someone    │
    │   actually built a prototype — but it's a   │
    │   UI-only prototype. No CLI integration,    │
    │   no species data, no stat system.          │
    │                                             │
    │   Those 18 species? Not in any file we      │
    │   could find. The CHAOS stat? Nonexistent.  │
    │                                             │
    └─────────────────────────────────────────────┘
```

What it *would have* looked like if it shipped:

```
    ┌──────────────────────────────────────────────────────┐
    │  $ claude "fix the auth bug"                         │
    │                                                      │
    │  ┌─────────┐                                         │
    │  │  ◉ ◉    │  Rindtop (Lv.7 Axolotl)                │
    │  │  ═══    │  CHAOS: ████████░░ 82%                  │
    │  │ /\_/\   │  SNARK: ██████░░░░ 64%                  │
    │  │ (• •)   │  MOOD: Chaotic Neutral                  │
    │  └─────────┘  "your auth is held together            │
    │                with duct tape and prayers"            │
    │                                                      │
    │  Claude: Let me look at the auth middleware...        │
    └──────────────────────────────────────────────────────┘
```

*We can dream.*

---

### :crescent_moon: KAIROS — The Dreaming Assistant

> *"Claude remembers across sessions via daily logs, then 'dreams' at night — a forked subagent consolidates your memories while you sleep."*

#### What the Hype Said

KAIROS was described as a persistent assistant mode where Claude would:
1. **Remember everything** across coding sessions via daily logs
2. At night, a **forked subagent** would wake up and "dream" — consolidating your memories, finding patterns, and preparing insights for the morning
3. You'd come back to your terminal and Claude would have **overnight insights** waiting for you

This sounded almost poetic. An AI that dreams about your code while you sleep.

#### What's Actually in the Code

**Two boolean config flags.**

```rust
// rust/crates/tools/src/lib.rs:2650-2661

"autoMemoryEnabled" => ConfigSettingSpec {
    scope: ConfigScope::Settings,
    kind: ConfigKind::Boolean,
    path: &["autoMemoryEnabled"],
    options: None,
},
"autoDreamEnabled" => ConfigSettingSpec {
    scope: ConfigScope::Settings,
    kind: ConfigKind::Boolean,
    path: &["autoDreamEnabled"],
    options: None,
},
```

That's it. The config fields are defined. They're parsed. They're stored.

**Nothing reads them. Nothing acts on them. There is no dream logic. There is no memory consolidation. There is no forked subagent.**

You can set `autoDreamEnabled: true` in your settings and exactly nothing will happen.

#### What the Full System Would Have Needed

```mermaid
graph LR
    subgraph "What Exists"
        A["autoMemoryEnabled: bool"]
        B["autoDreamEnabled: bool"]
    end

    subgraph "What's Missing (Everything Else)"
        C["Daily Log Writer"]
        D["Session Memory Store"]
        E["Nightly Cron Trigger"]
        F["Dream Subagent Fork"]
        G["Memory Consolidator"]
        H["Pattern Detector"]
        I["Morning Brief Generator"]
        J["Cross-Session Context"]
    end

    A -.->|"would enable"| C
    B -.->|"would trigger"| E
    C --> D
    E --> F
    F --> G
    G --> H
    H --> I
    D --> J

    style A fill:#ff9800,stroke:#e65100
    style B fill:#ff9800,stroke:#e65100
    style C fill:#ef5350,stroke:#c62828,color:#fff
    style D fill:#ef5350,stroke:#c62828,color:#fff
    style E fill:#ef5350,stroke:#c62828,color:#fff
    style F fill:#ef5350,stroke:#c62828,color:#fff
    style G fill:#ef5350,stroke:#c62828,color:#fff
    style H fill:#ef5350,stroke:#c62828,color:#fff
    style I fill:#ef5350,stroke:#c62828,color:#fff
    style J fill:#ef5350,stroke:#c62828,color:#fff
```

#### The Verdict

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   STATUS: CONFIG STUB                       │
    │   "THE DREAM THAT DOESN'T DREAM"            │
    │                                             │
    │   Two light switches installed in a house   │
    │   with no wiring. The switches flip. The    │
    │   labels say "MEMORY" and "DREAM". But      │
    │   there are no bulbs, no wires, no power    │
    │   grid. Just two switches in drywall.       │
    │                                             │
    └─────────────────────────────────────────────┘
```

---

### :world_map: ULTRAPLAN — Deep Execution Planning

> *"Sends complex planning to a remote Claude instance for up to 30 minutes. You approve the plan in your browser, then 'teleport' it back to your terminal."*

#### What the Hype Said

ULTRAPLAN was described as an ambitious remote planning system:
- Ship your planning task to a **remote Claude instance**
- It would run for up to **30 minutes**, deeply analyzing your codebase
- You'd get a **browser-based approval UI** to review the plan
- Then **"teleport"** the approved plan back to your terminal

#### What's Actually in the Code

**A local slash command that works. Really well, in fact — just not remotely.**

```rust
// rust/crates/claw-cli/src/main.rs:1629-1646

fn run_ultraplan(&self, task: Option<&str>) -> Result<(), Box<dyn std::error::Error>> {
    let task = task.unwrap_or("the current repo work");
    let prompt = format!(
        "You are /ultraplan. Produce a deep multi-step execution plan \
         for {task}. Include goals, risks, implementation sequence, \
         verification steps, and rollback considerations. Use tools \
         if needed."
    );
    let mut progress = InternalPromptProgressRun::start_ultraplan(task);
    match self.run_internal_prompt_text_with_progress(
        &prompt, true, Some(progress.reporter())
    ) {
        Ok(plan) => {
            progress.finish_success();
            println!("{plan}");
            Ok(())
        }
        Err(error) => {
            progress.finish_failure(&error.to_string());
            Err(error)
        }
    }
}
```

#### How It Actually Works

```
    $ /ultraplan "migrate the database to PostgreSQL 16"
         │
         ├── 1. Constructs planning prompt with your task
         ├── 2. Starts progress tracker ("Planning... 4s elapsed")
         ├── 3. Runs a FULL agentic conversation internally:
         │      ├── Claude can grep your codebase
         │      ├── Claude can read any file
         │      ├── Claude can search for patterns
         │      └── Claude can use any tool in the registry
         ├── 4. Outputs multi-step plan:
         │      ├── Goals
         │      ├── Risks
         │      ├── Implementation sequence
         │      ├── Verification steps
         │      └── Rollback considerations
         └── 5. Prints to terminal
```

No remote instance. No browser. No teleporting. But it's a genuinely useful feature that gives Claude full tool access during planning.

#### The Verdict

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   STATUS:  REAL & FUNCTIONAL                │
    │   (but simpler than advertised)             │
    │                                             │
    │   The "remote for 30 minutes" part is       │
    │   fiction. The "browser approval" is         │
    │   fiction. But /ultraplan itself is real,    │
    │   useful, and works with full tool access.   │
    │                                             │
    │   Think of it as "Claude plans harder"       │
    │   rather than "Claude phones a friend."      │
    │                                             │
    └─────────────────────────────────────────────┘
```

---

### :bee: Coordinator Mode — Multi-Agent Swarms

> *"Already accessible via `CLAUDE_CODE_COORDINATOR_MODE=1`. Spawns parallel worker agents that report back via XML notifications."*

#### What the Hype Said

Set an environment variable and unlock a **hive mind**:
- One coordinator agent orchestrates the work
- Multiple **worker agents** spin up in parallel
- Workers report progress back via **XML notification protocol**
- The coordinator merges results

#### What's Actually in the Code

**One archived TypeScript file** and some permission handlers:

```
Archived TS files:
├── coordinator/coordinatorMode.ts           # 1 module — the coordinator itself
├── hooks/toolPermission/handlers/
│   ├── coordinatorHandler.ts                # Permission handler for coordinator
│   └── swarmWorkerHandler.ts                # Permission handler for swarm workers
├── components/CoordinatorAgentStatus.tsx     # UI status component
└── utils/agentSwarmsEnabled.ts              # Feature flag check
```

In the Rust port? **Zero coordinator code.** Not a single reference.

#### BUT: Sub-Agent Spawning IS Real

While the *coordinator* is archived, the sub-agent system it was designed to orchestrate **does exist and works** in Rust:

```rust
// rust/crates/tools/src/lib.rs:1505-1583

fn execute_agent(input: AgentInput) -> Result<AgentOutput, String> {
    // 1. Generate unique agent ID
    let agent_id = make_agent_id();  // agent-{nanoseconds}

    // 2. Create manifest file (.claw-agents/agent-{id}.json)
    let manifest = AgentOutput {
        agent_id,
        name: agent_name,
        status: String::from("running"),
        // ...
    };
    write_agent_manifest(&manifest)?;

    // 3. Spawn as OS thread
    std::thread::Builder::new()
        .name(format!("claw-agent-{}", job.manifest.agent_id))
        .spawn(move || {
            // Run full conversation loop
            let mut runtime = build_agent_runtime(job)?
                .with_max_iterations(DEFAULT_AGENT_MAX_ITERATIONS);
            let summary = runtime.run_turn(job.prompt.clone(), None)?;
            // Persist result
            persist_agent_terminal_state(&job.manifest, "completed", ...);
        });

    Ok(manifest)
}
```

#### The Agent Lifecycle

```
    Agent Spawned
         │
         ▼
    ┌─────────────┐     ┌─────────────────────────────┐
    │   RUNNING    │────▶│  .claw-agents/              │
    │              │     │  ├── agent-{nanos}.json      │
    │  (OS thread) │     │  │   {                       │
    │              │     │  │     "agent_id": "...",     │
    └──────┬───────┘     │  │     "status": "running",  │
           │             │  │     "name": "explore-auth",│
           ▼             │  │     "model": "opus-4-6"   │
    ┌──────┴───────┐     │  │   }                       │
    │              │     │  └── agent-{nanos}.md         │
    │  COMPLETED   │     │      (output/results)        │
    │  or FAILED   │     └─────────────────────────────┘
    │              │
    └──────────────┘
```

#### The Verdict

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   COORDINATOR: ARCHIVED                     │
    │   "THE HIVE MIND THAT ISN'T"                │
    │                                             │
    │   The orchestration layer (coordinator      │
    │   mode) was never ported. But the worker    │
    │   bees (sub-agents) are alive and well.     │
    │   You just can't coordinate them yet —      │
    │   each agent runs independently.            │
    │                                             │
    │   It's like having a warehouse full of      │
    │   robots but no foreman.                    │
    │                                             │
    └─────────────────────────────────────────────┘
```

---

### :mailbox: UDS Inbox — Inter-Session Communication

> *"Multiple Claude sessions on your machine talk to each other over Unix domain sockets."*

#### What the Hype Said

Your machine could run **multiple Claude Code sessions** that communicate with each other over **Unix domain sockets (UDS)**. An inbox system would queue messages between sessions.

#### What's Actually in the Code

```
    ╔═══════════════════════════════════════╗
    ║                                       ║
    ║   $ grep -r "UDS" .                   ║
    ║   (no results)                        ║
    ║                                       ║
    ║   $ grep -ri "unix domain socket" .   ║
    ║   (no results)                        ║
    ║                                       ║
    ║   $ grep -ri "inbox" .                ║
    ║   (no results)                        ║
    ║                                       ║
    ║   $ grep -ri "ipc_socket" .           ║
    ║   (no results)                        ║
    ║                                       ║
    ╚═══════════════════════════════════════╝
```

**Zero. References. Anywhere.**

Not in the TypeScript archive. Not in the Python layer. Not in the Rust port. Not in comments, not in dead code, not in config, not in test files.

#### The Verdict

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   STATUS: FABRICATED / NEVER EXISTED        │
    │                                             │
    │   This is either:                           │
    │   a) A feature from a different project     │
    │      that got misattributed to Claude Code  │
    │   b) Pure rumor that spread because it      │
    │      *sounded* like something Claude Code   │
    │      would have                             │
    │   c) An idea that never made it past a      │
    │      Slack message                          │
    │                                             │
    │   The internet telephone game is powerful.   │
    │                                             │
    └─────────────────────────────────────────────┘
```

---

### :bridge_at_night: BRIDGE — IDE-to-CLI Communication

> The largest archived subsystem at **31 TypeScript modules.**

#### What It Was

A bidirectional communication layer connecting IDE extensions (VS Code, JetBrains) with the Claude Code CLI. This was a real, substantial system:

```
bridge/
├── bridgeApi.ts                 # API layer
├── bridgeConfig.ts              # Configuration
├── bridgeDebug.ts               # Debug utilities
├── bridgeEnabled.ts             # Feature gate
├── bridgeMain.ts                # Main loop
├── bridgeMessaging.ts           # Message protocol
├── bridgePermissionCallbacks.ts # Permission callbacks
├── bridgePointer.ts             # Pointer/cursor tracking
├── bridgeStatusUtil.ts          # Status utilities
├── bridgeUI.ts                  # UI layer
├── capacityWake.ts              # Wake-on-capacity
├── codeSessionApi.ts            # Code session API
├── createSession.ts             # Session creation
├── debugUtils.ts                # Debug tools
├── envLessBridgeConfig.ts       # Env-less config
├── flushGate.ts                 # Flush gating
├── inboundAttachments.ts        # File attachments
├── inboundMessages.ts           # Incoming messages
├── initReplBridge.ts            # REPL initialization
├── jwtUtils.ts                  # JWT authentication
├── pollConfig.ts                # Polling configuration
├── pollConfigDefaults.ts        # Poll defaults
├── remoteBridgeCore.ts          # Remote bridge core
├── replBridge.ts                # REPL bridge
├── replBridgeHandle.ts          # REPL handle
└── ... (6 more files)
```

#### Status: ARCHIVED — NOT PORTED

The entire Bridge system exists only as metadata references. The Rust rewrite does not include any IDE bridge functionality. The `compat-harness` crate extracts manifests from the upstream TS source but doesn't implement Bridge communication.

---

### :gear: Hook Pipeline — Tool Interception

> **Implemented but not connected.** The pipeline is fully coded and tested — it just never gets called.

#### How It Works (In Theory)

```
    Tool Call: Bash("rm -rf /tmp/test")
         │
         ▼
    ┌─────────────────────────────────────┐
    │  PreToolUse Hook                     │
    │                                      │
    │  For each hook command in config:    │
    │  1. Spawn shell subprocess           │
    │  2. Send JSON payload via stdin:     │
    │     {                                │
    │       "hook_event_name": "PreToolUse",│
    │       "tool_name": "Bash",           │
    │       "tool_input": {"command":...}, │
    │     }                                │
    │  3. Check exit code:                 │
    │     0 → ALLOW (continue)             │
    │     2 → DENY (block tool call)       │
    │     * → WARN (log but continue)      │
    └──────────────┬──────────────────────┘
                   │
                   ▼
         ┌─────────────────┐
         │  Tool Executes   │
         └────────┬────────┘
                  │
                  ▼
    ┌─────────────────────────────────────┐
    │  PostToolUse Hook                    │
    │  (same protocol, includes output)    │
    └─────────────────────────────────────┘
```

The Rust implementation (`runtime/src/hooks.rs`, 358 lines) includes:
- `HookRunner` struct with `run_pre_tool_use()` and `run_post_tool_use()`
- Full shell subprocess spawning with stdin/stdout/stderr capture
- Environment variable injection (`HOOK_EVENT`, `HOOK_TOOL_NAME`, etc.)
- JSON payload construction with parsed tool input
- Exit code protocol (0=allow, 2=deny, other=warn)
- Comprehensive test suite (allow, deny, warn scenarios)

**The problem:** `conversation.rs` (the main loop) never calls `HookRunner`. Tool execution happens without any hook checks.

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   STATUS: IMPLEMENTED BUT NOT WIRED         │
    │                                             │
    │   Imagine a fire alarm system: the sensors  │
    │   work, the sprinklers work, the siren      │
    │   works. But nobody connected the sensors   │
    │   to the sprinklers. Fire? The alarm knows. │
    │   The sprinklers just... don't care.         │
    │                                             │
    └─────────────────────────────────────────────┘
```

---

### :compass: Teleport — Symbol Navigation

> **Real and functional.** Jump to any file or symbol by name.

```rust
// rust/crates/claw-cli/src/main.rs:1650-1657

fn run_teleport(&self, target: Option<&str>) -> Result<(), Box<dyn std::error::Error>> {
    let Some(target) = target.map(str::trim).filter(|value| !value.is_empty()) else {
        println!("Usage: /teleport <symbol-or-path>");
        return Ok(());
    };
    println!("{}", render_teleport_report(target)?);
    Ok(())
}
```

Uses ripgrep under the hood to search for file names and content, then renders a navigation report. `/teleport conversation.rs` finds the file, shows relevant symbols, and gives you the path.

**Status: :green_circle: Real & working.**

---

## The Numbers

```
    ╔═══════════════════════════════════════════════════════════╗
    ║                    BY THE NUMBERS                         ║
    ╠═══════════════════════════════════════════════════════════╣
    ║                                                           ║
    ║  Original TypeScript Snapshot                              ║
    ║  ├── 1,902 TypeScript files                               ║
    ║  ├── 512,000+ lines of code                               ║
    ║  ├── 207 command entry points                              ║
    ║  ├── 184 tool entry points                                 ║
    ║  ├── 141 unique slash commands                             ║
    ║  └── 35 top-level subsystem directories                   ║
    ║                                                           ║
    ║  Rust Port                                                 ║
    ║  ├── 9 Rust crates                                         ║
    ║  ├── ~20,000 lines of Rust                                 ║
    ║  ├── ~20 slash commands implemented                        ║
    ║  ├── 18 built-in tools                                     ║
    ║  └── Full API client, OAuth, MCP, session management      ║
    ║                                                           ║
    ║  Python Reference Layer                                    ║
    ║  ├── 29 subsystem metadata archives                        ║
    ║  ├── JSON snapshots of every TS subsystem                  ║
    ║  └── Parity audit tooling                                  ║
    ║                                                           ║
    ║  Implementation Status                                     ║
    ║  ├── 3 features fully functional (ultraplan, teleport,     ║
    ║  │   sub-agents)                                           ║
    ║  ├── 1 feature implemented but not wired (hooks)           ║
    ║  ├── 2 config stubs (KAIROS memory/dreams)                 ║
    ║  ├── 4 archived/not ported (buddy, coordinator, bridge,    ║
    ║  │   vim)                                                   ║
    ║  └── 1 never existed (UDS inbox)                           ║
    ║                                                           ║
    ╚═══════════════════════════════════════════════════════════╝
```

---

## The Full Command Inventory

These 141 unique commands were found in the TypeScript snapshot. Only ~20 have Rust implementations:

<details>
<summary><strong>Click to expand all 141 commands</strong></summary>

| # | Command | Status |
|:-:|:--------|:------:|
| 1 | `add-dir` | :red_circle: Archived |
| 2 | `advisor` | :red_circle: Archived |
| 3 | `agents` | :yellow_circle: Partial |
| 4 | `ant-trace` | :red_circle: Archived |
| 5 | `api` | :red_circle: Archived |
| 6 | `autofix-pr` | :red_circle: Archived |
| 7 | `backfill-sessions` | :red_circle: Archived |
| 8 | `bash` | :green_circle: Implemented |
| 9 | `branch` | :red_circle: Archived |
| 10 | `break-cache` | :red_circle: Archived |
| 11 | `bridge` | :red_circle: Archived |
| 12 | `brief` | :red_circle: Archived |
| 13 | `btw` | :red_circle: Archived |
| 14 | `bughunter` | :green_circle: Implemented |
| 15 | `caches` | :red_circle: Archived |
| 16 | `chrome` | :red_circle: Archived |
| 17 | `clear` | :green_circle: Implemented |
| 18 | `color` | :red_circle: Archived |
| 19 | `commit` | :red_circle: Archived |
| 20 | `commit-push-pr` | :red_circle: Archived |
| 21 | `compact` | :green_circle: Implemented |
| 22 | `config` | :green_circle: Implemented |
| 23 | `context` | :red_circle: Archived |
| 24 | `conversation` | :red_circle: Archived |
| 25 | `copy` | :red_circle: Archived |
| 26 | `cost` | :green_circle: Implemented |
| 27 | `debug-tool-call` | :red_circle: Archived |
| 28 | `desktop` | :red_circle: Archived |
| 29 | `diff` | :green_circle: Implemented |
| 30 | `doctor` | :red_circle: Archived |
| 31 | `effort` | :red_circle: Archived |
| 32 | `env` | :red_circle: Archived |
| 33 | `exit` | :red_circle: Archived |
| 34 | `export` | :green_circle: Implemented |
| 35 | `extra-usage` | :red_circle: Archived |
| 36 | `fast` | :red_circle: Archived |
| 37 | `feedback` | :red_circle: Archived |
| 38 | `files` | :red_circle: Archived |
| 39 | `good-claw` | :red_circle: Archived |
| 40 | `heapdump` | :red_circle: Archived |
| 41 | `help` | :green_circle: Implemented |
| 42 | `hooks` | :red_circle: Archived |
| 43 | `ide` | :red_circle: Archived |
| 44 | `init` | :green_circle: Implemented |
| 45 | `insights` | :red_circle: Archived |
| 46 | `install` | :red_circle: Archived |
| 47 | `install-github-app` | :red_circle: Archived |
| 48 | `install-slack-app` | :red_circle: Archived |
| 49 | `issue` | :red_circle: Archived |
| 50 | `keybindings` | :red_circle: Archived |
| 51 | `login` | :red_circle: Archived |
| 52 | `logout` | :red_circle: Archived |
| 53 | `mcp` | :red_circle: Archived |
| 54 | `memory` | :green_circle: Implemented |
| 55 | `mobile` | :red_circle: Archived |
| 56 | `mock-limits` | :red_circle: Archived |
| 57 | `model` | :green_circle: Implemented |
| 58 | `onboarding` | :red_circle: Archived |
| 59 | `output-style` | :red_circle: Archived |
| 60 | `passes` | :red_circle: Archived |
| 61 | `perf-issue` | :red_circle: Archived |
| 62 | `permissions` | :green_circle: Implemented |
| 63 | `plan` | :red_circle: Archived |
| 64 | `plugin` | :red_circle: Archived |
| 65 | `pr_comments` | :red_circle: Archived |
| 66 | `privacy-settings` | :red_circle: Archived |
| 67 | `rate-limit-options` | :red_circle: Archived |
| 68 | `release-notes` | :red_circle: Archived |
| 69 | `reload-plugins` | :red_circle: Archived |
| 70 | `remote-env` | :red_circle: Archived |
| 71 | `remote-setup` | :red_circle: Archived |
| 72 | `rename` | :red_circle: Archived |
| 73 | `reset-limits` | :red_circle: Archived |
| 74 | `resume` | :green_circle: Implemented |
| 75 | `review` | :red_circle: Archived |
| 76 | `rewind` | :red_circle: Archived |
| 77 | `sandbox-toggle` | :red_circle: Archived |
| 78 | `security-review` | :red_circle: Archived |
| 79 | `session` | :green_circle: Implemented |
| 80 | `share` | :red_circle: Archived |
| 81 | `skills` | :yellow_circle: Partial |
| 82 | `stats` | :red_circle: Archived |
| 83 | `status` | :green_circle: Implemented |
| 84 | `statusline` | :red_circle: Archived |
| 85 | `stickers` | :red_circle: Archived |
| 86 | `summary` | :red_circle: Archived |
| 87 | `tag` | :red_circle: Archived |
| 88 | `tasks` | :red_circle: Archived |
| 89 | `teleport` | :green_circle: Implemented |
| 90 | `theme` | :red_circle: Archived |
| 91 | `thinkback` | :red_circle: Archived |
| 92 | `ultraplan` | :green_circle: Implemented |
| 93 | `upgrade` | :red_circle: Archived |
| 94 | `usage` | :red_circle: Archived |
| 95 | `version` | :green_circle: Implemented |
| 96 | `vim` | :red_circle: Archived |
| 97 | `voice` | :red_circle: Archived |
| ... | *+ ~44 internal/UI commands* | :red_circle: Archived |

</details>

---

## The Timeline

```
    March 9, 2026                March 31, 2026              April 1, 2026
         │                            │                           │
         ▼                            ▼                           ▼
    ┌─────────┐                 ┌───────────┐              ┌───────────┐
    │ Essay on │                 │ Source    │              │ Rust port │
    │ AI legal │                 │ exposed  │              │ built in  │
    │ ethics   │                 │ via npm  │              │ one night │
    │ published│                 │ .map file│              │ (OmX/OMO) │
    └─────────┘                 └───────────┘              └─────┬─────┘
                                                                 │
                                                                 │  Also April 1:
                                                                 │  - BUDDYBUDDY "teaser date"
                                                                 │  - The entire rewrite drops
                                                                 │
                                                                 ▼
                                                         ┌───────────────┐
                                                         │  Coincidence? │
                                                         │  In THIS      │
                                                         │  codebase?    │
                                                         │  ¯\_(ツ)_/¯   │
                                                         └───────────────┘
```

---

## All 29 Archived Subsystems

Every subsystem from the original TypeScript snapshot has been cataloged as JSON metadata:

| Subsystem | Modules | Description |
|:----------|:-------:|:------------|
| `assistant` | varies | Session history, agent orchestration |
| `bootstrap` | varies | Initialization and startup pipeline |
| `bridge` | **31** | IDE-to-CLI communication (largest) |
| `buddy` | 6 | Tamagotchi companion pet |
| `cli` | varies | CLI handlers and transports |
| `commands` | **207** | All slash commands |
| `components` | varies | React/Ink UI components |
| `constants` | varies | Configuration constants |
| `coordinator` | 1 | Multi-agent coordination |
| `entrypoints` | varies | App initialization |
| `hooks` | **104** | UI hooks and permission system |
| `keybindings` | varies | Keyboard shortcut system |
| `memdir` | varies | Persistent memory directory |
| `migrations` | varies | Config migrations |
| `moreright` | varies | Extended permissions |
| `native_ts` | varies | Native TypeScript utilities |
| `outputStyles` | varies | Output styling/theming |
| `plugins` | varies | Plugin loader and lifecycle |
| `remote` | varies | Remote session support |
| `schemas` | varies | Zod validation schemas |
| `screens` | varies | UI screens |
| `server` | varies | Server mode |
| `services` | **130** | API, OAuth, MCP, analytics, and more |
| `skills` | varies | Skill system and bundled skills |
| `state` | varies | State management |
| `types` | varies | TypeScript type definitions |
| `upstreamproxy` | varies | Proxy configuration |
| `utils` | varies | Shared utilities |
| `vim` | 5 | Vim mode (motions, operators, text objects) |
| `voice` | 1 | Voice mode (feature-flagged) |

---

## Feature Flags Found in TypeScript

The original build used Bun's `bun:bundle` for compile-time feature flags:

| Flag | What It Gates |
|:-----|:-------------|
| `PROACTIVE` | Proactive agent mode |
| `KAIROS` | Memory/dream system |
| `BRIDGE_MODE` | IDE bridge communication |
| `DAEMON` | Background daemon mode |
| `VOICE_MODE` | Voice input/output |
| `AGENT_TRIGGERS` | Scheduled agent triggers |
| `MONITOR_TOOL` | System monitoring tool |

Most of these are dead-code-eliminated in the production build, meaning even in the original TypeScript they were not enabled for users.

---

## Conclusion: What This Rewrite Actually Is

This repository contains a **Rust-first partial port** of a leaked TypeScript agent harness. It's honest about what it is and what it isn't:

**What works:**
- A real interactive CLI with REPL
- Full Anthropic API client with OAuth and streaming
- Sub-agent spawning with thread-based execution
- `/ultraplan` for deep execution planning
- `/teleport` for symbol navigation
- MCP client support (stdio)
- Session management and compaction
- Config system with CLAW.md discovery

**What's half-built:**
- Hook pipeline (coded, not wired)
- Plugin system (framework exists, no loader)
- Skills (local loading only, no registry)

**What's archived:**
- BUDDYBUDDY, Coordinator Mode, Bridge, Vim mode, Voice mode
- 120+ slash commands from the original TypeScript

**What never existed:**
- UDS Inbox (zero references anywhere)

**What's suspicious:**
- Everything about April 1, 2026

---

## About the Author

This deep dive was written by **Vladyslav Podoliako** — serial entrepreneur, AI builder, and someone who reads codebases the way some people read mystery novels.

**More from Vlad:**

- **Newsletter:** [vladsnewsletter.com](https://www.vladsnewsletter.com/) — weekly insights on AI, product building, and the business of technology
- **Website:** [vladyslavpodoliako.com](https://vladyslavpodoliako.com/)
- **Telegram:** [@belkinsmain](https://t.me/belkinsmain) — join the conversation with AI builders and enthusiasts

**Products by Vlad:**

| | |
|:--|:--|
| [**Belkins.io**](https://belkins.io/) | B2B lead generation & appointment setting |
| [**Folderly**](https://folderly.com/) | Email deliverability — inbox, not spam |
| [**Meetrick.ai**](https://meetrick.ai/) | AI-powered meeting intelligence |
| [**LinguaLive.ai**](https://lingualive.ai/) | AI conversation partner for languages |

---

*Last updated: April 2, 2026*
*Analysis performed against the `claw-code-main` repository by tracing actual source lines.*

> **Disclaimer:** This repository is not affiliated with, endorsed by, or maintained by Anthropic.
> This analysis is for educational and research purposes only.
