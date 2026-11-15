# Stanislav Gonorovskii

19 years across full-stack and AI/ML.
I build the plumbing under LLM-powered products: agent runtimes, trading systems and media pipelines.
Most of my open source right now is tooling for coding agents. [orno](https://github.com/DoctorMozg/orno) enforces a contract at runtime, [mozg-ai-relay](https://github.com/DoctorMozg/mozg-ai-relay) relays messages between Claude Code, Codex and friends, [mozg-eval-pipelines](https://github.com/DoctorMozg/mozg-eval-pipelines) runs evals for skills, and [weaft](https://github.com/DoctorMozg/weaft) compiles them.

**Python, Rust, TypeScript, C/C++.**
*LLM agent infrastructure · agent evals · RAG systems · gRPC services · trading automation · GenAI media pipelines.*

## Start here

### [orno](https://github.com/DoctorMozg/orno): terraform plan, but for agents
Put an agent loop on a CI runner, feed it one bad prompt, and it will burn a weekend of tokens before anyone notices. With *orno* you write down in YAML what the agent may do (iterations, tools, effects, tokens). Step over the line and it gets killed on the spot. Every LLM call is recorded, so a run replays exactly when you need to know what happened. One binary, also usable as a GitHub Action.
`Rust` `GitHub Actions` `LLM Agents` `Event Sourcing` · **v0.3, released**

### [claude-pipelines](https://github.com/DoctorMozg/claude-pipelines): agents all the way down
The *Claude Code* plugins I work with every day: `/build`, `/debug`, `/review-branch`, `/deep-research` and about 40 more. The pipeline is built with agents and runs agents. Either elegant or a war crime, depending on the day.
`Python` `Shell` `Claude Code` `Multi-agent` · **active**

### [mozg-ai-relay](https://github.com/DoctorMozg/mozg-ai-relay): agents texting each other, with a chaperone
Claude Code on several accounts, Codex, Pi and OpenCode can send each other messages by name. A small local broker sits in the middle and holds the rules (allowed routes, hop limits, turn caps) where no agent can reach them. If a work agent writes to a personal one, the message waits until a human approves it.
`Python` `SQLite` `Claude Code` `Codex` `MCP` · **v0.2**

### [kavzi-trader](https://github.com/DoctorMozg/kavzi-trader): three agents walk into a futures market
A personal research rig for Binance Futures. A rule-based **Scout** throws away ~90% of candles before a single token is spent. Whatever survives goes to an **Analyst** LLM, then to a **Trader** LLM that makes the call. Risk and execution stay in plain async Python. Every decision lands in Redis Streams, and no fill exists without a record of why it happened.
`Python` `PydanticAI` `Binance API` `Redis Streams` · **research project, paper trading**

## Also on the bench

- **[mozg-eval-pipelines](https://github.com/DoctorMozg/mozg-eval-pipelines)**: unit tests for prompts. Does the right skill fire on Claude Code, Codex, OpenCode and Pi, and is the plugin any better than no plugin? `Python` · **pre-release**
- **[weaft](https://github.com/DoctorMozg/weaft)**: write a skill once, compile it for Claude Code, Cursor and `AGENTS.md`, each getting what its host can actually do. `Rust` · **v0.1**
- **[mozg-godot-pipelines](https://github.com/DoctorMozg/mozg-godot-pipelines)**: Godot 4 plugins for Claude Code and Codex. A check passes when the Godot log says so, not when the exit code does. `Python` · **active**
- **[mozg-outreach](https://github.com/DoctorMozg/mozg-outreach)**: finds leads or job openings, cites a source for every field and drafts letters in your voice. It never hits send. `Python` `React` · **v0.1**
- **[cartoon-genai](https://github.com/DoctorMozg/cartoon-genai)**: FLUX.1, Wan2.2, ElevenLabs, MusicGen and Claude wired into a 9:16 video studio that fits on one GPU. `Python`

## Work

Earlier roles spanned full-stack systems, AI infrastructure and voice/speech platforms. The job was the same each time with a different stack: build the boring layer correctly so the product team above it can move fast.

---

Building something in AI and want to compare notes? Write to drmozg@gmail.com.
