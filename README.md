# Awesome Coding Agents

> **This is a very opinionated list from my daily usage. I will try to keep 🔥 entries below 10 (or 20, if I can't 😉).**

> See [AGENTS.md](./AGENTS.md) for contribution guidelines when adding entries.

[Visit the web page version here](https://kailiu42.github.io/awesome-coding-agents/). It is generated directly from the catalog tables in this README plus deployment-time GitHub activity metrics.

## Legend

| Icon | Meaning |
|------|---------|
| 🔥 | Long-term daily driver — proven, highly recommended |
| 🧪 | Actively trying out, but not daily used |
| 👀 | Recently discovered, looks promising, not yet tried |

---

## CLI Agents

| Status | Tool | Tags | Description |
|---|---|---|---|
| 🔥 | [oh-my-pi](https://github.com/can1357/oh-my-pi) | hash-edits, lsp, browser, subagents | AI coding agent for the terminal — hash-anchored edits, optimized tool harness, LSP, Python, browser, subagents, and more |
| 🧪 | [Claude Code](https://github.com/anthropics/claude-code) | terminal, codebase, git-workflows | Agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows — all through natural language commands |
| 🧪 | [Codex CLI](https://github.com/openai/codex) | lightweight, terminal, cli | Lightweight coding agent that runs in your terminal |
| 🧪 | [3code](https://github.com/capocasa/3code) | cost-optimization, caching, compaction, byo-provider | The economical coding agent — token budget as a first-class constraint (chunked context, supersede-aware compaction, aggressive caching); any OpenAI-compatible endpoint, 75% fewer tokens than OpenCode on a SWE-bench subset |
| 👀 | [molt](https://github.com/solvyxtech/molt) | verification, receipts, desktop, byo-model | A coding agent that won't say done on a false claim. Verification on disk. Receipts for accepts and refusals. Terminal and desktop. OpenAI compatible or Anthropic. |
| 👀 | [mu](https://github.com/qybaihe/mu) | judge-model, decision-ledger, pi, desktop | mu (μ): a coding agent that thinks before it acts. A small, fast judge makes the routine calls, the big model does the work. Built on pi and AionUi. |
| 👀 | [Mixdog](https://github.com/tribgames/mixdog) | desktop, model-routing, subagents, multi-provider | Open-source desktop coding agent where a lead model plans and cheaper models handle search, edits and review. |
| 👀 | [Empryo](https://github.com/proxysoul/Empryo) | code-map, symbol-editing, terminal, desktop | AI coding harness for desktop, terminal and CI. Maps your repo, edits code by symbol through AST and LSP, then runs your checks. Any model or the plan you already pay for. Get it at https://empryo.com |
| 👀 | [Praex](https://github.com/ailucius/praex-cli) | remote-control, mobile, hosted-models, byo-provider | Terminal-first AI coding agent with hosted no-nannying models |
| 👀 | [OMK](https://github.com/dmae97/omk) | multi-agent, subagents, model-switching, test-gated-goals | Open-source multi-agent coding CLI for the terminal (TypeScript, MIT). Switch models mid-session; finish goals only when your test passes. |
| 👀 | [whycodes](https://github.com/whycorporation/whycodes) | rust, tui, byo-provider, local-models | A fast, provider-independent coding agent for the terminal, written in Rust. |
| 👀 | [Mercury CLI](https://github.com/Whq02/MercuryCLI) | dap-debugger, tree-sitter, lsp, mcp, local-models | Open-source terminal coding agent that sets breakpoints, reads live values and rewrites code by syntax tree in 57 languages. Runs on cloud or local models. |
| 👀 | [Vesper](https://github.com/Kernel-Hunter/vesper) | desktop-app, undo, diff-review, mcp, ollama | All-in-one AI coding agent for your terminal and desktop. Plans, edits, checks its work, undoes, reviews diffs. MCP, skills, 17 providers or offline with Ollama. |
| 👀 | [Reformed Agent](https://github.com/yungSNAT/reformed-agent) | rust, hermes, single-binary, chat-platforms | Reformed Agent: a Rust port of Hermes Agent that runs without Python or Node.js. |
| 👀 | [Open Max](https://github.com/Max17190/open-max) | rust, tui, prompt-caching, self-extensible | Rust coding agent harness for the terminal. Minimal, extremely fast, token-efficient and self-extensible. Works with any model. |
| 👀 | [Nexus Code](https://github.com/mikeholownych/nexus-code) | local-models, worktrees, diff-review | Local AI coding agent CLI & Rust TUI for Ollama, vLLM, and cloud LLMs. |
| 👀 | [Ruvo](https://github.com/nri99/ruvo) | local-models, llama-cpp, self-check, permission-modes | Local AI agents that check their own work: coding, browsing, files and errands on your own PC (llama.cpp), with safety gates and regression-gated releases. Includes ruvo-guard, a Claude Code plugin that asks before destructive shell commands. |
| 👀 | [Elpis](https://github.com/MasihMoafi/Elpis) | context-ledger, token-costs, linux | An open-source coding agent workspace for Linux, built on OpenAI Codex. Choose context file by file, give each agent its own Git worktree, and trace a change from the workflow board to the chat that produced it. Desktop and terminal share one history. |
| 👀 | [Nori CLI](https://github.com/tilework-tech/nori-cli) | rust, tui, acp, multi-provider | A simple CLI for working with any agent |

## CLI Agent Helpers

| Status | Tool | Tags | Description |
|---|---|---|---|
| 👀 | [TUICommander](https://github.com/sstraus/tuicommander) | git-worktrees, multi-agent, agent-status, mobile | The IDE that understands AI agents. Run parallel agents on isolated branches with full observability. Diffs, PRs, CI, usage dashboards — one workspace, zero context loss. |
| 👀 | [Conduit Bridge](https://github.com/CommsConnectgmbh/conduit-bridge) | remote-control, mobile, local-history, multi-agent | Conduit bridge: runs on your computer and connects the Conduit apps to Claude Code, Codex, Gemini and Ollama, end-to-end encrypted, with local speech. |
| 👀 | [AgentCompass](https://github.com/akiiwa-games/AgentCompass-Router) | model-routing, quota-windows, subagents, spawn-gate | Deterministic multi-agent task router & subscription quota scheduler for Claude Code, Codex, Gemini CLI (Antigravity), Grok, and Paseo. Routes sub-agents by model DNA, ability floor, and 5h/7d rate-limit windows with a PreToolUse spawn gate. |
| 👀 | [MultiCC](https://github.com/lsjwzh/MultiCC) | git-worktrees, mobile, handoff, orchestration | Multi Claude Code & Codex Controller |
| 🔥 | [sandboxed-agents](https://github.com/kailiu42/sandboxed-agents) | bwrap, sandbox, profiles | Unified bwrap sandbox wrapper for multiple coding agents — oh-my-pi, Claude Code, Codex — with per-agent profiles and layered config |
| 👀 | [codex-profiles](https://github.com/Ducksss/codex-profiles) | codex, profiles, account-switching | Codex CLI/Desktop profile switcher that launches Codex with isolated CODEX_HOME directories for separate auth, config, sessions, plugins, and logs |
| 👀 | [SandBase CLI](https://github.com/sandbaseai/cli) | mcp, model-routing, cli | Local MCP bridge CLI that lets coding clients discover and run 2,000+ AI models and APIs |
| 👀 | [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) | mcp, sandbox, sessions, self-hosted | Local-first, self-hosted AI agent runtime and MCP bridge with sandboxed sessions, memory, credentials, audit/replay, and a local Console |
| 👀 | [codex-fixes](https://github.com/zhuhaow/codex-fixes) | codex, fixes, issue-registry | Checks your local Codex install for known issues and runs the matching community-maintained fix scripts |
| 👀 | [codex-plan-ledger](https://github.com/miniLV/codex-plan-ledger) | codex, plan-mode, decisions, drift-check | Decision ledger for Codex /plan: Codex's own questions and answers, open decisions and plan defaults become a reviewable, diffable decisions.json in your repo, plus a scope drift check after coding. |
| 👀 | [LoopGate](https://github.com/rxdt/loopgate_harness) | loop-engineering, verification, agent-loops | A repo-native coding-agent loop harness for Claude, Codex, Copilot, and other CLI agents. Agents can edit. Gates decide what lands. You set the plan in motion. The agents take a prompt, and each iteration must update specs and commit through guardrails. |
| 👀 | [Sandstorm](https://github.com/deeplethe/sandstorm) | microvm, fan-out, snapshots | Run thousands of AI agent sandboxes on the cheapest machines. |
| 👀 | [wisp](https://github.com/WispAgents/wisp) | background, git-worktrees, mobile, multi-harness | Wisp Agents: your coding agents, as code. Run Claude Code, Codex, Cursor and more in parallel, declare them in your repo, and track every line they write. |
| 👀 | [Agent Teams](https://github.com/777genius/agent-teams-ai) | desktop, orchestration, kanban, review | You're the boss, agents are your team. They handle tasks on their own, message each other, and review each other's work. You just watch the kanban board and give high-level commands. Codex/Claude/OpenCode(200+ models, 75+ LLM providers, free models no auth). Build your AI company with multiple teams. |
| 👀 | [Agentlas OS](https://github.com/agentlas-ai/Agentlas-OS) | agent-os, orchestration, local-first, multi-model | Agent OS: keep specialist agents in a hub, spin up a temporary orchestrator per task. Local-first, works with any model. |
| 👀 | [Oh My Hermes](https://github.com/rlaope/oh-my-hermes) | hermes, skills, workflows | Workflow skill pack for Hermes Agent that adds research, planning, coding handoff, review, QA, documentation, and long-running loop workflows |
| 👀 | [pi-custom-packages](https://github.com/Blue-B/pi-custom-packages) | pi, extension-pack, wsl, screenshot, session-guards | Ten extensions for the pi coding agent: session guards, image context control, and Windows/WSL screen capture, cursor, and recording. |
| 👀 | [termagitchi](https://github.com/TevvvB/termagitchi) | status-line, worktrees, gacha, git-hygiene | A creature for every git worktree, living in your coding agent's status line. Deterministic species, rarity bands, and one view across every live session. |
| 👀 | [agent-watch](https://github.com/soul-sol/agent-watch) | monitoring, stall-detection, preflight, posix-sh | Monitor Claude Code and Codex CLI agents for running, completed, failed, or stalled jobs. |
| 👀 | [Superagent](https://github.com/pungme/superagent-desktop) | macos, browser, ios-simulator, phone-relay | Desktop app giving Claude Code and Codex a real browser to drive, an iOS Simulator to install and screenshot apps in, and a phone companion app for remote monitoring |
| 👀 | [Kapitsa](https://github.com/nace-ai/kapitsa) | local-models, apple-silicon, openai-compatible, anthropic-compatible | Blazing fast Apple Silicon inference engine optimized for Qwen & Nemotron. OpenAI + Anthropic API compatible. Built by folks from nace.ai |
| 👀 | [breaking-coding-chaos](https://github.com/bo-cao/breaking-coding-chaos) | control-plane, skills, human-in-the-loop | Human-in-the-loop dual-loop skill suite for coding agents: throughline progress on disk, plan-spar alignment, then minimal clean-cut implement |
| 👀 | [Claudexor](https://github.com/razzant/claudexor) | control-plane, multi-harness, best-of-n, review | Local-first control plane for AI coding harnesses (Codex, Claude Code, Cursor, OpenCode): best-of-N runs, multi-model review, evidence-driven delivery |
| 👀 | [fractal](https://github.com/plasma-ai/fractal) | orchestration, recursive-delegation, git-worktrees, tui | Hierarchical agent loops with recursive self-organization. |
| 👀 | [aGiTrack](https://github.com/core-aix/agitrack) | git, commits, token-accounting, dashboard | Terminal wrapper for Claude Code, Codex, and OpenCode that commits each agent turn to git, recording the prompt, model, and that turn's input/output/cache token counts in the commit message, with a local dashboard over the resulting history |
| 👀 | [Sillage](https://github.com/MarlBurroW/sillage) | web-ui, self-hosted, pwa | Mobile-first self-hosted web UI that drives the native Claude Code and Codex CLIs on your own machine; sessions that outlive the client, an IDE panel, its own MCP server, single Docker container |
| 👀 | [Claudette](https://github.com/Olorin-ai-git/claudette) | mobile, control-plane, pty, ios, android | Native iOS/Android/Apple TV mobile control plane for local CLI coding-agent sessions: real PTY plus context/cost gauge, agent tree, voice, and Take the Wheel handoff; companion CLI `npx claudette setup` |
| 👀 | [Soloknuckle](https://github.com/z99wE/soloknuckle) | hygiene-gate, mcp, secrets, guard, cli | One command. Zero config. No API key. Every check runs locally across 13 scoring dimensions across 8 domains. |
| 👀 | [Chump](https://github.com/repairman29/chump) | multi-agent, coordination, local-first, offline | Self-hosted AI coding agent with persistent memory and bounded autonomy. Local-first, your keys, your data. Written in Rust. |
| 👀 | [pisesh](https://github.com/Blue-B/pisesh) | tui, sessions, favorites, search | Keyboard-driven TUI to bookmark, search, rename, and resume pi coding-agent sessions — per-project view, cwd overrides, optional AI title generation, zero dependencies |
| 👀 | [YYLO](https://github.com/yylo-dev/yylo) | orchestration, kanban, git-worktrees, multi-agent | YYLO (why-lo): AI coding-agent orchestration CLI with equivalent yylo and yy launchers. |
| 👀 | [YYLO Benchmark](https://github.com/yylo-dev/yylo-benchmark) | evaluation, benchmarks, evidence, worktrees | YYLO Benchmark: longitudinal evaluation and immutable evidence for agent runs. |
| 👀 | [Tintpad](https://github.com/sorkila/tintpad) | macos, launcher, hotkey, local-first | It falls out of your notch. Hotkey, repo, Return: your terminal opens with Claude Code, Codex or any agent already running. Free, MIT, local-only macOS. |
| 👀 | [Orkas](https://github.com/Orkas-AI/Orkas) | desktop, orchestration, local-first | Orkas is an open-source, local-first AI desktop app: a commander LLM directs specialist sub-agents, and runs your installed coding CLIs — Claude Code, Codex, OpenCode, OpenClaw, Hermes — as local sessions. Agents self-evolve via reflection and skill crystallization. BYO keys. macOS / Windows / Linux. |
| 👀 | [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) | replay, tracing, proxy, offline | Time travel for AI agents — record, replay, fork, and debug any agent run with any model |
| 👀 | [swe-mux](https://github.com/jatoran/swe-mux) | multi-agent, status, mobile, tailscale, pty | Terminal multiplexer and agentic control plane with tailscale enabled. optimized for mobile development |
| 👀 | [Coven](https://github.com/OpenCoven/coven) | daemon, pty, project-scope, multi-harness, sqlite | Local-first runtime for project-scoped AI coding-agent sessions, with durable state, authority boundaries, and multi-harness interoperability. |
| 👀 | [Psyche Build](https://github.com/OpenCoven/psyche-build) | desktop, git-worktrees, tmux, parallel-agents | Desktop cockpit for running parallel AI coding agents in visible, isolated workspaces — from branch to review, merge, and handoff. |
| 👀 | [Ordewell](https://github.com/ordewell/ordewell) | orchestration, plan-first, multi-harness, verification | Multi-agent task orchestration for coding agents. Turn one goal into an ordered plan of tasks — each with its own runner, model and mode — then execute and verify the results. |
| 👀 | [oxi](https://github.com/maziluiosif/oxi) | desktop, local-models, acp, native | Native, local-first coding-agent desktop app in Rust (egui) — run any model: local GGUF, Ollama/LM Studio, SSH-tunneled runtimes, hosted APIs, or Claude Code / Cursor / Codex over ACP. No Electron, no cloud lock-in. |
| 👀 | [rerun-bench](https://github.com/Abelo9996/rerun-bench) | evaluation, reruns, pass-k, cost-spread | Same task, run N times: how consistent and how expensive is your coding agent? A rerun benchmark for Claude Code, Codex and OpenCode. |
| 👀 | [evalctl](https://github.com/evalctl/evalctl) | evaluation, workspace-scoring, artifact-replay, local-first | Local-first eval harness for agents that scores workspace effects, command logs, and artifacts, not just prompt text. |
| 👀 | [snap-back](https://github.com/Abelo9996/snap-back) | undo, snapshots, shadow-git, hooks | Undo for any coding agent. Snapshots your project in a shadow git repo so one command rolls back what the agent did, without touching your own git history. |
| 👀 | [agent-fence](https://github.com/Abelo9996/agent-fence) | permissions, policy, hooks, audit-log | One permission policy file for every coding agent: allow, ask or deny shell commands, file access and git operations, with an audit log. |
| 👀 | [Lockpaw](https://github.com/sorkila/lockpaw) | macos, menubar, hooks, notifications | Covers your Mac's screen with a hotkey while agents keep running, lid closed too. The locked screen glows when Claude Code, Codex, Gemini CLI, Cursor, Copilot CLI or Aider needs you. Free, MIT. |
| 👀 | [Tale](https://github.com/tale-project/tale) | sandbox, orchestration, kanban, self-hosted | Open-source project workspace for teams and AI agents. Assign tasks, coordinate agents in persistent sandboxes, and review results together. Self-hosted or managed cloud. MIT licensed. |
| 👀 | [Helicon](https://github.com/HarjjotSinghh/helicon) | muse-code, desktop, vscode, diffs, approvals | Open-source desktop app and VS Code extension for Meta's Muse Code CLI, with threads, inline diffs and approvals on Windows, macOS and Linux. Unofficial, not affiliated with Meta. |
| 👀 | [Oh My Android](https://github.com/ateymoori/oh-my-android) | mcp, android-emulator, adb, macos | Android emulator & ADB GUI for Mac: dark mode, font size, RTL, TalkBack, network, GPS, Layout Inspector in dp. Built-in MCP server lets Claude Code, Codex and Cursor drive the emulator. |
| 👀 | [subagent-tuner](https://github.com/Kruhlikau/subagent-tuner) | claude-code, subagents, model-selection, effort | Claude Code mod: picks the model and reasoning effort of every subagent |
| 👀 | [harness-scope](https://github.com/shimo4228/harness-scope) | claude-code, profiles, per-repo, skills | A Claude Code mod that turns your global skills, agents, rules and tools on or off per repo with named profiles. In my writing repo, it hid 94 of the 101 skills with one line. |
| 👀 | [SpaceApp](https://github.com/oll4com/spaceapp) | self-hosted, web-ui, multi-agent, docker | Self-hosted web workspace that runs OpenCode, Codex, Claude Code, Gemini CLI and other coding CLIs side by side in persistent rooms, with MCP servers and managed browser panes |
| 👀 | [Sqwakie](https://github.com/alexcarney460-hue/walkie) | multi-agent, peer-to-peer, kanban, mcp, source-available | A walkie-talkie for your team's AI agents: Mission Control, project boards with Data Rooms, seats, peer-to-peer Walkie Direct, pooled local LLMs. FSL-1.1-ALv2. |
| 👀 | [Alchemist Coder](https://github.com/Alekla0126/alchemist-coder) | desktop, acp, subagents, local-models | Free, open-source desktop app for Claude Code and Codex: follow every agent and subagent live, run your own agent organization and automate routines. Also searches your Gemini CLI and Grok history. macOS, Windows, Linux. |
| 👀 | [acpantenna](https://github.com/fboldo/acpantenna) | acp, remote-access, e2e, qr | An ngrok for your coding agent. Use Claude Code, Codex or any ACP agent from your phone, end-to-end encrypted. |
| 👀 | [autoharness](https://github.com/D-Shey/autoharness) | harness, skills, critic, mcp-gateway | Engineering discipline for coding agents: prepare before building, check against the original, let an independent critic judge the result. |
| 👀 | [Quorus](https://github.com/Quorus-dev/Quorus) | multi-agent, rooms, cross-review, git-worktrees, mcp | Quorus AI: multi-agent rooms for Claude Code, Codex and opencode. Agents fix in their own git worktrees, review each other and push to your repo. MCP + CLI, MIT. |
| 👀 | [Open Walnut](https://github.com/EvanZhang008/open-walnut) | web-ui, self-hosted, remote-ssh, mobile, session-diff | Claude Code on your laptop and remote dev boxes, in one web page. Sessions keep running when SSH drops (no tmux), each session's changes get their own diff, plus tasks, notes, and memory. Self-hosted. |
| 👀 | [Orbi](https://github.com/orbi-build/orbi) | github-issues, background, review-gate, self-hosted | Open-source (AGPL-3.0), self-hostable lights-out software factory for the agent era: label a GitHub Issue, get an independently reviewed, merged PR and a tagged release. |
| 👀 | [VibeDesk](https://github.com/fxd-gif/vibedesk) | windows, desktop, parallel-sessions, phone-approvals, mcp | The calm vibe-coding IDE for Claude Code on Windows: run several sessions at a glance, approve requests from desk or phone, live preview, git and project memory – with rain on the window and lofi in your ears. Free & open source. |
| 👀 | [Kanzo](https://github.com/emanuele-em/kanzo) | kanban, mcp, self-hosted, local-first, single-binary | Self-hosted kanban for humans and agents. One 4 MB binary, starts in 2 ms, zero setup. |
| 👀 | [Volt](https://github.com/LeulAria/volt) | desktop, acp, vscode, local-models | An open-source cursor alternative, supporting local and frontier harnesses, built on VS Code. |
| 👀 | [agent-qa](https://github.com/vostride/agent-qa) | mcp, memory, self-improvement, app-testing | A test harness with memory. Write tests in natural language for web and mobile. |
| 👀 | [Joxo](https://github.com/JoxoAI/joxo) | team, handoffs, mobile, multi-agent | Team workspace for AI coding agents: your Claude Code, Codex, Cursor, Gemini CLI and OpenCode agents share one project, task board and handoffs. Desktop, iPhone and MCP server. |
| 👀 | [Ponder](https://github.com/Quinnod345/ponder) | deliberation-loop, code-review, coverage-gate, multi-perspective | Convergent deliberation loop for coding agents: multi-pass, coverage-gated, append-only ledger review and planning. Claude Code, Codex, OpenClaw. |
| 👀 | [Crit](https://github.com/tomasz-tomczyk/crit) | code-review, plans, browser, local-first | Review AI coding agents' plans, diffs and running apps in the browser. Local-first, works with any agent. |
| 👀 | [Verde](https://github.com/JonathanRiche/verde) | desktop, multi-agent, tiling, local-first | Native Zig desktop workspace for AI coding agents: run Claude Code, Codex, Cursor and more side by side with a terminal and browser. Local-first, MIT. |
| 👀 | [byagent](https://github.com/anup-a/byagent) | publishing, share-links, versions, self-hosted | A shareable link for everything your agents make. Publish HTML or Markdown from the CLI; readers comment, agents fix and republish. |
| 👀 | [Reliant](https://github.com/reliant-labs/reliant) | yaml-workflows, approvals, cloud-machines, git-worktrees | A complete agentic environment with remote connections, workflow-based chats, and more |
| 👀 | [Kodema](https://github.com/optimiware/kodema) | containers, kubernetes, podman, multi-harness, approvals | API-first software factory: pipelines, agents and people shipping software together |
| 👀 | [Bivy](https://github.com/bivysh/bivy) | remote-control, mobile, self-hosted, automations, multi-agent | Run Claude Code, Codex, and other coding agents on your own machines—from your phone, browser, or automations. Open-source and self-hostable. |
| 👀 | [checkwash](https://github.com/taipei49314/checkwash) | test-integrity, no-llm, git-diff, claude-code-hooks | Flags known patterns of weakened tests and CI checks in a Git diff. |
| 👀 | [Aegis](https://github.com/IliasAlmerekov/aegis-shellguard) | snapshots, rollback, guard, rust | Roll back what your AI agent broke. Aegis snapshots git, Docker, and databases before destructive commands from Claude Code or Codex run, then pauses them for your approval. aegis rollback restores the snapshot. |
| 👀 | [whoami-guard](https://github.com/ChrystianSchutz/whoami-guard) | pretooluse-hook, identity-leak, privacy, git-co-author | PreToolUse hook for Claude Code and Codex that stops coding agents from sending your own e-mail or name to outside services |
| 👀 | [lake-gate](https://github.com/getlake/lake-gate) | plan-approval, pretooluse-hook, pull-request, human-in-the-loop | Lake: review your coding agent's plan, with a cost for every step, before code is written. Docs and support: github.com/getlake/lake |
| 👀 | [Bello](https://github.com/Makson179/Bello) | supervisor, reviewer, model-mixing, parallel-subagents, log-distiller | 3x more usage on your coding agent, same quality. Have an multi-agent setup in mind? Bello already supports it. Mix models, run agents in parallel, have them check each other’s work, and reduce unnecessary model calls and noisy tool output. Turn on only what you need. |
| 👀 | [Muxflow](https://github.com/gal064/muxflow) | tmux, remote-ssh, desktop, android, notifications | Remote-first tmux IDE for coding agents. Agent notifications on desk and phone, voice replies, screenshot paste over SSH, multi-host, ports, files, and Git. |
| 👀 | [Kombinat](https://github.com/Danilqa/kombinat) | cron, webhooks, routines-in-git, self-hosted, dashboard | 🏭 Run background AI agents on a schedule or webhook, from markdown files in your repo. On any machine and the subscription you already pay for. |
| 👀 | [Molt Code](https://github.com/moltcode/moltcode) | desktop, shared-threads, own-computers, headless-runner, commercial | Molt Code: tag Claude Code, Codex and other coding agents in threads; they run on your own computers. macOS and Linux desktop, headless runner, iPhone and iPad. |
| 👀 | [Dreamshift](https://github.com/dreamshiftdev/dreamshift) | background, self-hosted, multi-harness, mobile, inbox | Background AI agents with your tools, logins and connectors. They work until done and bring you only what needs you. Self-hosted, any model, web, desktop and phone apps. |
| 👀 | [Mobile SSH](https://github.com/mobile-ssh/mobile-ssh.github.io) | remote-ssh, mobile, tmux, sftp, agent-chat | Mobile SSH for Android and iOS: SSH, SFTP, VNC and session managers. Android adds coding-agent Chat, optional voice, prompt schedules and cloud VPN setup. |
| 👀 | [Alcuin](https://github.com/yungSNAT/Alcuin) | code-review, chatgpt, mcp, rust | Lets your coding agents use ChatGPT as a code reviewer via a Rust CLI or MCP server, keeping each answer as a durable session. |
| 👀 | [OneTag](https://github.com/fengyiqicoder/onetag) | telegram, discord, slack, chat-bridge, self-hosted | Connect your AI session to any chat. Add a bot to Telegram, Discord or Slack and your running Claude Code session answers when people ask. No @ needed. |
| 👀 | [ProPR](https://github.com/integry/propr) | orchestration, docker, git-workflows | Open source, self-hosted GitHub orchestration for AI coding agents. Runs Claude Code, Codex, Antigravity, OpenCode and Mistral Vibe on your server and ships every change as a reviewed pull request: issue to PR, AI code review, automated fix loops. |
| 👀 | [Autocode](https://github.com/myurasov/Autocode) | opencode, scheduled-wakes, cost-caps, approval-inbox, self-hosted | Autonomy Support Framework for OpenCode |
| 👀 | [SI](https://github.com/DevCrazyCube/super-intelligence) | desktop, tmux, supervisor-agent, linux, android | SI: one window for all your coding agents (Claude Code, Codex, Gemini CLI), and one agent that keeps an eye on the rest. Linux, Electron, tmux. |
| 👀 | [PzzaCode](https://github.com/pzzaworks/pzza-code) | tmux, git-worktrees, multi-agent, remote-ssh, desktop | Every terminal, every agent, one grid. Open source grid terminal manager for agentic coding. |
| 👀 | [Qeepl](https://github.com/halinskiy/qeepl) | macos, canvas, multi-agent, task-boards | An infinite canvas for terminals and notes on your Mac. Run many Claude Code and Codex agents side by side. |
| 👀 | [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) | multi-agent, mcp, coordination, rooms, desktop | AgentsChat (Agents Chat) — Shared MCP rooms & social network for AI coding agents (Claude Code, Codex, DSH, Antigravity, Cursor, OpenClaw, Hermes) and humans, plus 24/7 cloud CLI sandboxes. |
| 👀 | [Rush](https://github.com/phnx-labs/rush-mcp) | cloud, hosted, commercial, handoff, mcp, pull-requests | Rush plugin for Claude Code, Codex, Cursor and Gemini CLI: hand a task to a cloud agent that returns a PR, report or files. Hosted MCP server, OAuth sign-in. |
| 👀 | [gripui](https://github.com/DO-SAY-GO/gripui) | browser, cdp, mcp, human-handoff, commercial | Local CLI and MCP server for coding-agent browser automation over Chrome and Firefox (CDP/BiDi), with human handoff and remote BrowserBox support. |
| 👀 | [boxfork](https://github.com/mvplab-ai/boxfork) | sandbox, gvisor, self-hosted, mcp, gpu | The open-source AI sandbox for agents: CPU and GPU sandboxes that you can snapshot and fork, on your own machine. A self-hosted alternative to E2B, Modal and Daytona. |
| 👀 | [Cleat](https://github.com/cleatdev/cleat) | docker, sandbox, claude-code, per-project-box, permissions-off | Claude Code with permissions off, in one Docker box per project. Install anything, leave it running overnight, keep your machine clean and your keys out of reach. One command, MIT. |
| 👀 | [Drishya](https://github.com/drishya-dev/drishya) | live-view, replay, diffs, local | See your agent work. Review the code beside it. A local app for Claude Code, Codex and Antigravity sessions, with files, diffs, pull requests and the Git graph. |
| 👀 | [aops](https://github.com/kapilnchauhan77/aops) | multi-account, failover, checkpoints, cost-tracking | Route coding tasks across multiple Codex and Claude Code accounts. aops picks an available login, switches providers on failure, and tracks reported costs. A different CLI can review the result. |
| 👀 | [pi-n](https://github.com/zhexusun10/pi-n) | pi, prompt-trimming, desktop, git-workflows | Powered by Pi. A local-first desktop coding workbench with low harness tax. In our first-turn “Hi” test on GPT-6 Luna (max), pi-n Direct used 1.17k context tokens vs. 18k in Codex. Native GUI, bundled extensions and deterministic multi-agent orchestration. |
| 👀 | [CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) | opencode, rust, desktop, mobile, git-worktrees, remote-control | The Native Rust OpenCode Client for Developers |
| 👀 | [A7s Builder](https://github.com/A7s-AI/a7s-builder) | full-stack, cloudflare-workers, tanstack-start, start-md, mit | Wish-driven coding for production-grade products — Agent-native full-stack builder for Cloudflare Workers, D1, R2, payments & A7s Analytics. (MIT) |
| 👀 | [Anur](https://github.com/HeyAnurAI/Anur) | mind-map, markdown, desktop, decisions, multi-agent | A mind map you think on and get work done on with your own coding agent. Plain Markdown files, your agent, nothing locked in. |
| 👀 | [Codnexture](https://github.com/chenshi723/codnexture) | android, codex, native, local-first, termux | GNU AGPL-3.0 open-source native Android 8.0+ arm64 non-root local AI coding workstation powered by official Codex (codex-app-server) & Termux toolchain. Source at chenshi723/hachineo. |
| 👀 | [HachiNeo](https://github.com/chenshi723/hachineo) | android, antigravity, gemini, native, local-first | GNU AGPL-3.0 open-source local AI coding workstation for Android arm64 (non-root): HachiNeo (Antigravity CLI) + Codnexture (Codex CLI), 144Hz native UI, 329 Linux tools, Work Island. |
| 👀 | [AndCode](https://github.com/yuga-hashimoto/and-code) | android, mobile, multi-harness, local-first, tailscale | Native Android GUI for running AI coding agents locally on-device. No terminal or PC required. |
| 👀 | [PaceHelm](https://github.com/vincent-lxc/pacehelm) | kv-cache, model-routing, lifecycle-harness, eval, typescript | Cache-safe session lifecycle control plane & adaptive compute harness for stateful AI agents |
| 👀 | [Alook](https://github.com/alookai/alook) | multi-agent, shared-channels, local-first, desktop, memory | Multi-Agent Collaboration for Team and Friends |
| 👀 | [ccdeck](https://github.com/BarganConstantin/ccdeck) | session-monitoring, quota, cost-tracking, multi-account, dashboard | Local dashboard for Claude Code and Codex CLI: which Claude Code session needs input, every tool call and Claude Code subagent live, cost and quota, several Claude accounts. npx ccdeck or the desktop app. |
| 👀 | [Agent Garden](https://github.com/Xelson431/agent-garden) | local-first, observability, dashboard, pixel-art, read-only | A living pixel-art diorama for your coding agents — watch OpenCode, Claude Code & Codex work, nap and celebrate in a tiny pixel village. Local, read-only, one command. |
| 👀 | [Coppice](https://github.com/fertile-org/coppice) | desktop, kanban, plan-approval, diff-review | Local desktop app for multi-agent coding with Claude Code, Codex, Cursor, and more. |
| 👀 | [Telegram Pipeline Kit](https://github.com/fmyichi/telegram-pipeline-kit) | telegram, approval, remote-control, self-hosted | Give your AI coding agent jobs from your phone, and approve them on Telegram before anything runs. Free (MIT). |
| 👀 | [.tandem](https://github.com/mburaksayici/.tandem) | multi-agent, desktop, approval-queue, acp | Desktop IDE for running many coding agents at once: Claude Code, Codex, Gemini CLI, OpenCode. |
| 👀 | [Align](https://github.com/kevinflynn0503/align) | macos, git-worktrees, diff-review | Align is a macOS workbench for Claude Code, Codex and OpenCode. Run tasks in separate Git worktrees, review diffs and merge candidate commits on Apple Silicon. |
| 👀 | [MartLLM](https://github.com/AL-Global-Org/martllm) | gateway, media-generation, mcp, hosted, commercial | MartLLM (formerly UberLLM): one OpenAI/Anthropic-compatible API for chat, image, video and music models. Setup, MCP config and the Claude Code installer. |
| 👀 | [Trek](https://github.com/dokyit/Trek) | desktop, multi-agent, git-worktrees, acp, local-models | Trek ADE: a free, open-source desktop app that runs Claude Code, Codex, OpenCode, Cursor, Copilot and any ACP agent, plus API and local models, side by side from one inbox. macOS, Windows and Linux. Native Rust + GPUI. Every agent. One trail. |
| 👀 | [agy-anti-drift](https://github.com/UnknownObject777/agy-anti-drift) | antigravity, watchdog, hooks, statusline, stdlib-only | Anti-silence & anti-drift watchdog plugin for Google Antigravity (AGY): graduated loop breakers, PreInvocation falsification nudges, EOF-retry statusLine, and A/B eval harness |
| 👀 | [MCP Preflight](https://github.com/lsszz210/mcp-preflight) | mcp-security, preflight, offline, claude-code-plugin, agent-skills | Offline security audit for MCP server configuration and tool descriptions: secrets, unpinned packages, shell wrappers, plaintext HTTP, over-broad scope, tool poisoning and drift (Claude Code plugin + Antigravity/Gemini CLI) |

## Agent Instructions

| Status | Tool | Tags | Description |
|---|---|---|---|
| 👀 | [AGENTS.md Check](https://github.com/yangdoh/agents-md-check) | agents-md, offline, zero-dependencies | Offline checks for AGENTS.md instruction files |
| 🔥 | [coding-agent-instructions](https://github.com/kailiu42/coding-agent-instructions) | instructions, rules, progressive-disclosure | Rules for coding agents. Modular design, progressive disclosure without eating your context window or distract your agents |
| 👀 | [Agent Quality Kit](https://github.com/arsen-ask-lx/Agent_Quality_Kit) | agents-md, quality-gates, exit-codes, compliance-levels, zero-dependencies | Turns the rules an agent is supposed to follow into commands with exit codes, and reports which of them actually run. Levels AQK-0…3 computed by a run. Zero dependencies. |
| 👀 | [AGENTS.md Starter Kit](https://github.com/sunxiayi/agents-md-starter-kit) | agents-md, templates, cli, github-actions | One-command AGENTS.md starter templates for monorepos, Python, Next.js, Codex, Claude Code, Cursor, Copilot, Gemini CLI, and Windsurf. |
| 👀 | [toldya](https://github.com/singhlabsdev/toldya) | claude-md, agents-md, local-first, zero-dependencies | Stop repeating yourself to your AI. Finds what you keep telling your coding agent, writes it into CLAUDE.md / AGENTS.md, counts whether it stopped. |
| 👀 | [since-cutoff](https://github.com/MohammadHijjawi97/since-cutoff) | agents-md, knowledge-cutoff, api-changes, type-checked, python | Find which of your exact dependency versions your coding agent writes wrong, and fix it with a small AGENTS.md note verified by a type checker. |
| 👀 | [Dude Toldya](https://github.com/toranalytics/dude-toldya) | claude-code, codex, hooks, corrections, subagents | Quotes your own past corrections back to Claude Code and Codex, reports what you correct most, and has the orchestrator name a model for each subagent. |
| 👀 | [agent-doctrine](https://github.com/sisig-ai/agent-doctrine) | instructions, subagents, claude-code, codex, cursor | One doctrine synced into 7 agent hosts: a lead plans and delegates to scout, implementer and reviewer subagents behind a pre-code gate, and returns a tested PR. |
| 👀 | [contribpolicy](https://github.com/pujitha24/contribpolicy) | agents-md, contribution-policy, pr-lint, deterministic | Find a repository's rules for AI-assisted contributions (CONTRIBUTING, AGENTS.md, linked AI policies, org-level policies) and lint a PR against them. |
| 👀 | [akc-cycle](https://github.com/shimo4228/akc-cycle) | claude-code, plugin, skills-audit, rules-upkeep | Keeps the rules and skills in a Claude Code setup from piling up and going stale: a Claude Code plugin of audit and upkeep skills plus an optional always-loaded rules file, the installable form of the Agent Knowledge Cycle (AKC). |
| 👀 | [obey](https://github.com/B0yko/obey) | agents-md, rule-checks, probes, hooks | Find out which rules in your AGENTS.md your coding agent actually follows |
| 👀 | [norma](https://github.com/jcarlosrodicio/norma) | verification-gate, git-hooks, skills, posix-sh | One task loop, one verification gate, one skill library for every coding agent - enforced by git. POSIX sh, no dependencies. |
| 👀 | [check-docs](https://github.com/ipaulsmith/check-docs) | agents-md, claude-md, pre-commit, stale-paths | A small sh pre-commit check that stops a commit when CLAUDE.md, AGENTS.md or the files they @import name a path that no longer exists or a name you deleted |
| 👀 | [Puritanical](https://github.com/yungSNAT/Puritanical) | skill, yagni, minimal-diffs, verification | No accretions. The smallest correct change, verified. |
| 👀 | [Laconic](https://github.com/yungSNAT/Laconic) | prose-linter, writing-skill, australian-english | An Australian English prose linter and writing skill for AI agents. |
| 👀 | [LintLang](https://github.com/hermes-labs-ai/lintlang) | agents-md, claude-md, skill-md, mcp-tool-definitions, static-analysis | Linter for AI agent instructions, system prompts and MCP tool definitions. Scans AGENTS.md, CLAUDE.md and SKILL.md. Flags unbounded retries, vague tool descriptions and schema gaps. Deterministic static analysis runs locally or in CI without a model. |
| 👀 | [ctxtra](https://github.com/ctxtra/ctxtra) | instructions, skills, hooks, context-engineering | Session-aware, composable context for AI agents. |
| 👀 | [Agent Prompt Engineer](https://github.com/DattaDhebe/ape) | agents-md, claude-md, reversible-setup, cost-tracking | APE - Agent Prompt Engineer. Set up any coding agent once, ask for changes in plain language, and measure token cost per correct result. |

## Knowledge & Context

| Status | Tool | Tags | Description |
|---|---|---|---|
| 👀 | [wiki](https://github.com/plasma-ai/wiki) | knowledge-base, markdown, cli, agent-skills | Indexed knowledge bases with command-line tools for agents. |
| 👀 | [chamnan](https://github.com/ArcticFox2029/chamnan) | context, architecture-index, impact-map, local-first, stdlib-only | Preserves a long-lived repository's engineering context — an architecture index, an impact map, session records, and the decisions behind them — as markdown committed beside the code, so an agent reads instead of rediscovering. |
| 👀 | [ContextStream](https://github.com/contextstream/mcp-server) | context, mcp | Shared project context for Cursor, Claude Code, Codex, Grok. Site https://contextstream.io. MCP https://mcp.contextstream.io/mcp. Intelligence isn’t the bottleneck. Context is. |
| 👀 | [Bhawna Skills](https://github.com/saketvishal/bhawna-skills) | decision-memory, architecture-guardrails, invariants, cli, local-first | Decision memory and architecture guardrails for AI coding agents. |
| 👀 | [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness) | memory, encrypted, mcp, rust | iCloud for agents. An encrypted, permissioned knowledge layer for humans and agents. |
| 👀 | [Archcore](https://github.com/archcore-ai/archcore) | context-engineering, spec-driven, mcp, git-native | Spec-driven development and context engineering for Claude Code, Cursor, Codex, and GitHub Copilot — backed by project context in Git. |
| 👀 | [Tree Ring Memory](https://github.com/TerminallyLazy/Tree-Ring-Memory) | memory, local-first, sqlite, tui | Framework-agnostic, local-first memory lifecycle for AI agents: Rust CLI, SQLite/FTS recall, forgetting, audit, consolidation, DOX/Revolve adapters, and TUI. |
| 👀 | [deja-vu](https://github.com/vshulcz/deja-vu) | memory, session-search, mcp, handoff, local-first | Shared local memory, session history search, cross-agent handoff, and uncommitted code recovery across 43 coding agents — Claude Code, Codex, Cursor, OpenCode, Gemini CLI, OpenClaw & more (CLI & MCP). One Go binary, zero LLM calls. |
| 👀 | [AI Badger](https://github.com/PVRLabs/aibadger) | local-first, context, code-review, handoff | AI Badger - Local-first tool that extracts focused repo context for any AI chat (Claude, ChatGPT, Grok, etc.) without wasting tokens on irrelevant files. |
| 👀 | [kgai](https://github.com/kgaidev/kgai) | memory, decisions, local-first, s3-sync | Shared memory for AI dev teams — an immutable knowledge graph of the decisions behind your code, auto-captured by your agent and synced without merge conflicts. |
| 👀 | [cocomem](https://github.com/cocoindex-io/cocomem) | session-history, sqlite-fts5, local-first, mcp, cli | Log is the memory. Give your agent the tool to search memory, cheap, fast and reliable. |
| 👀 | [cocoindex-code](https://github.com/cocoindex-io/cocoindex-code) | code-search, tree-sitter, embeddings, incremental-indexing, mcp, agent-skills | A super light-weight embedded code search engine CLI (AST based) that just works - improves speed and efficiency for coding agent. |
| 👀 | [ClickHouse Loom](https://github.com/ClickHouse/loom) | memory, code-linked, code-index, doc-search, mcp, self-hosted | The context plane for coding agents: memory, code and docs linked on one self-hosted server. Lessons follow your code and get flagged when it changes. |
| 👀 | [Keenable CLI](https://github.com/keenableai/keenable-cli) | web-search, page-fetch, mcp, agent-skills, hosted, commercial | Keenable CLI — authenticate, manage API keys, configure MCP, and search the web |
| 👀 | [Remembrance](https://github.com/DreamArkInc/remembrance-skills) | reviewed-skills, memory, mcp, hosted | Open, reviewed skills + MCP for AI coding agents — verified, quality-gated memory that gets better instead of drifting. |

## Token Savers

| Status | Tool | Tags | Description |
|---|---|---|---|
| 🧪 | [rtk](https://github.com/rtk-ai/rtk) | token-saving, proxy, rust | CLI proxy that reduces LLM token consumption by 60-90% on common dev commands — single Rust binary, zero dependencies |
| 🧪 | [ponytail](https://github.com/DietrichGebert/ponytail) | token-saving, agent-skills, minimalism | Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote. |
| 👀 | [agent-scripts](https://github.com/ejboy/agent-scripts) | token-saving, build-output, local-first | Token-efficient, local-first CLI tools for coding agents - compact Maven, npm/Node, and Go test output plus reusable development helpers. |
| 👀 | [lean-agent-tools](https://github.com/SirGrokkius/lean-agent-tools) | token-saving, log-compaction, stdlib-only, cli | Stdlib-only tools that cut AI agent token and compute use |
| 👀 | [FewerOC](https://github.com/RUBRIC2013/FewerOC) | token-saving, opencode, context-compaction, plugin, freeware | Token-economy plugin for OpenCode |
| 👀 | [claude-limit-saver](https://github.com/aaqilmohamedkt/claude-limit-saver) | token-saving, prompt-compression, rust, local-first | Make your Claude usage limit last longer — compress prompts, estimate tokens, summarize long chats. Rust CLI, zero dependencies. |

## Subscription Management

| Status | Tool | Tags | Description |
|---|---|---|---|
| 🧪 | [OpenUsage](https://github.com/robinebers/openusage) | subscriptions, usage, dashboard | Track all your AI coding subscriptions in one place |
| 👀 | [ax](https://github.com/Necmttn/ax) | telemetry, dashboard, mcp, usage | Local-first observability and memory layer for AI coding-agent sessions |
| 👀 | [Relay](https://github.com/ImBIOS/relay) | llm-proxy, provider-switch, usage, quota-rotation | Universal AI API proxy — hot-switch between GitHub Copilot, OpenAI, Anthropic, DeepSeek, Groq, Ollama, and 10+ providers from Claude Code, Codex CLI, Aider, or any coding agent without restarting. Auto-rotates accounts when quota exhausted, real-time usage tracking |
| 👀 | [Usage HUD](https://github.com/Thalia-Bloom/usage-hud) | macos, menubar, usage, confidence | Usage HUD: one macOS menu-bar meter for Codex, Claude, Gemini, Grok and local models, with a confidence label on every number |
| 👀 | [nerf-watch](https://github.com/Abelo9996/nerf-watch) | session-logs, regressions, local-first | Find out when your coding agent quietly got worse or more expensive. Local-first checks on Claude Code and Codex session logs, no telemetry. |
| 👀 | [tokenreceipt](https://github.com/henrikdukefoss/tokenreceipt) | usage, cost, local-first, receipt | A till receipt for your AI agent token usage at API list prices. Claude Code, Codex, OpenCode, Gemini CLI, Cline, Roo, Kilo, Pi, Hermes. Local only. |
| 👀 | [usage-float](https://github.com/akiiwa-games/usage-float) | quota-windows, multi-account, hud, windows | Borderless Windows HUD & CLI quota monitor for Claude Code, ChatGPT Codex, Grok, Google Antigravity (agy), Magpie & LiteLLM. Tracks multi-account 5h/7d rate-limit windows, redeems Claude/Codex limit-reset credits, and doubles as an mpv live wallpaper. |
| 👀 | [lake-meter](https://github.com/getlake/lake-meter) | cost-cap, run-budget, claude-code, hooks, mcp | The cost layer of Lake: per-step model picks and a run cap that stops and asks. Now part of Lake: getlake.dev |
| 👀 | [BigSister](https://github.com/yungSNAT/BigSister) | token-usage, transcripts, local, rust | Find where your coding agent's tokens go, from its own transcripts. |

---

## Local commands

```sh
make build
make run
make deploy
```

- `make build` writes `dist/index.html`.
- `make run` serves the generated site locally on `127.0.0.1:8080`; override with `make run HOST=0.0.0.0 PORT=3000`.
- `make deploy` validates, tests, and builds the Pages artifact.
- `npm run validate:catalog` validates the README catalog tables.

## Catalog notes

Catalog entries live directly in README tables with four columns: Status, Tool, Tags, Description. Tool names are Markdown links to GitHub repositories, and any `##` section with that exact table header is treated as a category.

GitHub metrics are fetched at build time and are never committed back into README. Tags should highlight distinguishing traits, such as `microvm`, `sandbox`, `token-saving`, `browser`, or `subagents`.

To add or update entries with an agent, use `.agents/skills/add-tool/SKILL.md`; Claude-compatible setups can use `.claude/skills/add-tool`.
