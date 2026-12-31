<div align="center">

<img src="assets/banner.svg" alt="Martin Holy, agent-driven debugging and market research" width="100%">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ylohnitram-1e2329?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ylohnitram)
[![Website](https://img.shields.io/badge/Web-ylohnitram.dev-1e2329?style=flat-square&logo=googlechrome&logoColor=white)](https://ylohnitram.dev)
[![Email](https://img.shields.io/badge/Mail-martin%40ylohnitram.dev-1e2329?style=flat-square&logo=gmail&logoColor=white)](mailto:martin@ylohnitram.dev)
[![Boneli](https://img.shields.io/badge/Boneli-agent_debugging-f6465d?style=flat-square)](https://github.com/Replikanti/boneli)
[![MIE](https://img.shields.io/badge/MIE-BTC_research-F7931A?style=flat-square&logo=bitcoin&logoColor=white)](https://github.com/Replikanti/mie)
[![Agentis](https://img.shields.io/badge/Agentis-agent_runtime-0ecb81?style=flat-square)](https://github.com/Replikanti/agentis)

</div>

I build agents that do real work and systems that read markets. Right now that is Boneli, agent-driven debugging in an isolated sandbox, and MIE, Rust research machinery for the BTC perpetual. Both are built through the harnesses that let LLM agents run unattended. Prague, remote, with 15+ years of deployment automation, DevOps and platform engineering underneath.

```text
bug report → replica → reproduction → root cause → fix → pull request
market state → regime → conditional behavior → bias → location → trigger → execution → outcome
```

Measure first. An edge counts only if it survives replay, out-of-sample validation and an honest attempt to refute it, and "no suitable strategy" is a valid answer. Same rule for agents. A fix counts only when its reproduction test goes from red to green in a clean sandbox.

### Currently building

| Project | Area | What it is |
|---|---|---|
| [**Boneli**](https://github.com/Replikanti/boneli) | `agent debugging` | Agent-driven debugging, in Rust. Builds a replica of the application with data for every bug, reproduces the bug in it, finds the root cause with verified citations and opens the fix as a pull request. Agents run in its own sandbox runtime with no network and no secrets, and a fix passes only when the reproduction test goes from red to green in a clean environment. The runner is open source under Apache 2.0. In development. |
| [**MIE**](https://github.com/Replikanti/mie) | `btc perps` | Market Intelligence Engine for the BTCUSDT perpetual, in Rust. Maps market state, regime and order flow, measures how the market behaves in each context, and only then discovers and validates strategies. Agents run the research loop, never the numbers. |

### Other projects

| Project | Area | What it is |
|---|---|---|
| [**Agentis**](https://github.com/Replikanti/agentis) | `agent runtime` | Open-core platform for autonomous agents: Rust runtime, agent DSL and evolution engine, with capability-based security and cognitive budgets. |
| [**Agentis Colonies**](https://github.com/Replikanti/agentis-colonies) | `agent federations` | Ready-to-run federations under Apache 2.0: a development colony that takes issues to merged PRs, protocol monitoring, security research. |
| [**flat-cyborg**](https://github.com/Replikanti/flat-cyborg) | `llm cli harness` | PTY harness for driving LLM CLIs (Claude Code and others) from scripts and daemons, in Rust. |
| [**sdlc-bench**](https://github.com/Replikanti/sdlc-bench) | `benchmark` | Finds the cheapest (model, effort) tier per engineering task class. |

**Day job:** Senior AI Software Engineer at [Avvoka](https://www.avvoka.com/), building an AI engineering factory: a GitLab-integrated multi-agent harness that writes, reviews and ships production code.

**Expert work:** AI Evals Expert (coding agents) at [micro1](https://www.micro1.ai/) since December 2026. micro1 picked my eval from its Eval Hackathon and offered me paid expert work. I build reinforcement learning environments that test AI models on real software engineering work in the terminal.

### Stack

```yaml
languages:  Rust, TypeScript, Python, Bash, SQL, Pine Script
markets:    Binance USDⓈ-M futures (WebSocket, REST, public archive), TradingView
order flow: order book, CVD, open interest, volume profile, market structure
data:       Parquet, deterministic replay, live/replay equivalence
sandboxing: Linux namespaces, seccomp, Landlock, cgroup v2
agents:     harnesses and runtimes, multi-agent federations, Claude Code automation
infra:      GCP / GKE, Docker, Terraform, GitHub Actions
tools:      Git, Vim, Claude Code, Fedora
```

### Track record

| Project | Period | What it was |
|---|---|---|
| [grand-rounds](https://github.com/Replikanti/agentis-colonies/tree/main/grand-rounds) | 08/2026 – 09/2026 | Rare disease diagnosis and drug repurposing federation for the MVA Hackathon 2026 by Sage Bionetworks. [Innovation Award](https://huggingface.co/spaces/SageBio/rare-disease-real-kid-mva-hackathon-2026/discussions/37) across both tracks |
| [dark-factory](https://github.com/Replikanti/agentis-colonies/tree/main/dark-factory) | 07/2026 – 11/2026 | Autonomous security research federation: invariant fuzzing, symbolic execution (Halmos), fork-state verification. First Immunefi submission rated Critical, closed as a duplicate |
| [Ralph Platform](https://github.com/Replikanti/ralph-platform) | 01/2026 – 03/2026 | Production-ready digital labor automation platform built with AI-augmented engineering patterns |
| [FlowLint](https://flowlint.dev) | 11/2025 – 03/2026 | Open-source static analysis suite for n8n: AST-based linting engine, CLI, GitHub App, Chrome Extension |
| Pine Script indicators | 12/2024 – 08/2025 | [Opening range breakout](https://github.com/ylohnitram/tradingview-indicators), [volume-trend](https://github.com/ylohnitram/pinev6_volumetrend) start-of-trend detector (volume + RSI), [position alerts](https://github.com/ylohnitram/tradingview-position-alert) from TradingView to Telegram |
| [price-action-analyzer](https://github.com/ylohnitram/price-action-analyzer) | 02/2025 – 03/2025 | Binance OHLCV → fair value gaps, order blocks, liquidity sweeps, swing highs/lows → AI-written swing and intraday market-structure analysis on Telegram |

### Open to

Market microstructure and quant research · trading infrastructure · agent sandboxing and debugging tools · agent harnesses, runtimes and federations · Rust · open-source developer tools

---

<div align="center"><sub>reproduce the bug · map the market · measure the edge</sub></div>
