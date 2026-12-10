# Stanislav Gonorovskii

19 years across full-stack and AI/ML.
I build the plumbing under LLM-powered products: agent runtimes, trading systems and media pipelines.
Most of my open source right now is tooling for coding agents. [orno](https://github.com/DoctorMozg/orno) runs agent workflows as code you can replay and resume, [mozg-ai-relay](https://github.com/DoctorMozg/mozg-ai-relay) relays messages between Claude Code, Codex and friends, [mozg-eval-pipelines](https://github.com/DoctorMozg/mozg-eval-pipelines) runs evals for skills, and [weaft](https://github.com/DoctorMozg/weaft) compiles them.

**Python, Rust, TypeScript, C/C++.**
*LLM agent infrastructure · agent evals · RAG systems · gRPC services · trading automation · GenAI media pipelines.*

## Start here

<a href="https://github.com/DoctorMozg/orno"><img src="assets/hero/orno.webp" alt="orno" width="100%"></a>

### [orno](https://github.com/DoctorMozg/orno): snapshot tests for agent workflows
Agent runs that nobody watches are improvised transcripts: you learn what they cost after the bill, and last Thursday's failure can't be reproduced. With *orno* the workflow is one JavaScript file. `plan()` declares what the agents may do (tools, effects, tokens, dollars), and `run()` makes the calls. Every call is recorded, so `orno replay` reruns the whole thing offline with no API key, and a changed prompt fails loudly instead of quietly going live. Kill a run at call 19 of 23, `--resume`, and pay for 4. Parallel coders get their own git worktrees, and only work that passes the tests gets merged. One Rust binary for CI, cron or tests, plus SDKs for Node and Python.
`Rust` `JavaScript` `LLM Agents` `Record/Replay` · **v2.3, released**

<a href="https://github.com/DoctorMozg/mozg-eval-pipelines"><img src="assets/hero/mozg-eval-pipelines.webp" alt="mozg-eval-pipelines" width="100%"></a>

### [mozg-eval-pipelines](https://github.com/DoctorMozg/mozg-eval-pipelines): unit tests for prompts
A skill that fires on the wrong question fails quietly, and you only notice when the agent does something odd. *mozg-eval* puts a number on it. One YAML case file runs on Claude Code, Codex CLI, OpenCode and Pi and answers three questions: does the right skill fire and stay silent on near-misses, does the agent do the job once it fires, and is the setup any better than the bare agent. You get precision, recall and confidence intervals, A/B runs between two setups, JUnit for CI and a GitHub Action. A demo case catches a misrouted skill, fails, and passes again after a two-line fix to the skill's description.
`Python` `Claude Code` `Codex` `Evals` `PydanticAI` · **v0.3, on PyPI**

<a href="https://github.com/DoctorMozg/claude-pipelines"><img src="assets/hero/claude-pipelines.webp" alt="claude-pipelines" width="100%"></a>

### [claude-pipelines](https://github.com/DoctorMozg/claude-pipelines): agents all the way down
The *Claude Code* plugins I work with every day: `/build`, `/debug`, `/review-branch`, `/deep-research` and about 40 more. The pipeline is built with agents and runs agents. Either elegant or a war crime, depending on the day.
`Python` `Shell` `Claude Code` `Multi-agent` · **active**

<a href="https://github.com/DoctorMozg/mozg-video-plugins"><img src="assets/hero/mozg-video-plugins.webp" alt="mozg-video-plugins" width="100%"></a>

### [mozg-video-plugins](https://github.com/DoctorMozg/mozg-video-plugins): a film crew in the terminal
Six *Claude Code* plugins that take a video from a one-line idea to its upload text. **dramaturgy** writes the brief, script, cast and shot list without generating a single frame. **fal-media** runs that plan on fal.ai behind a spend guard: with no budget set, every paid call is denied. **animation** draws 2D and 3D takes locally, **ffmpeg-render** or **davinci-resolve** cut the master, and **publish** writes titles and captions that fit each platform. The plugins talk through versioned JSON contracts, not shared code.
`Python` `Claude Code` `fal.ai` `DaVinci Resolve` `ffmpeg` · **v0.45**

<a href="https://github.com/DoctorMozg/mozg-ai-relay"><img src="assets/hero/mozg-ai-relay.webp" alt="mozg-ai-relay" width="100%"></a>

### [mozg-ai-relay](https://github.com/DoctorMozg/mozg-ai-relay): agents texting each other, with a chaperone
Claude Code on several accounts, Codex, Pi and OpenCode can send each other messages by name. A small local broker sits in the middle and holds the rules (allowed routes, hop limits, turn caps) where no agent can reach them. If a work agent writes to a personal one, the message waits until a human approves it.
`Python` `SQLite` `Claude Code` `Codex` `MCP` · **v0.2**

<a href="https://github.com/DoctorMozg/kavzi-trader"><img src="assets/hero/kavzi-trader.webp" alt="kavzi-trader" width="100%"></a>

### [kavzi-trader](https://github.com/DoctorMozg/kavzi-trader): three agents walk into a futures market
A personal research rig for Binance Futures. A rule-based **Scout** throws away ~90% of candles before a single token is spent. Whatever survives goes to an **Analyst** LLM, then to a **Trader** LLM that makes the call. Risk and execution stay in plain async Python. Every decision lands in Redis Streams, and no fill exists without a record of why it happened.
`Python` `PydanticAI` `Binance API` `Redis Streams` · **research project, paper trading**

## Also on the bench

<table>
<tr>
<td width="96"><a href="https://github.com/DoctorMozg/weaft"><img src="assets/thumb/weaft.webp" alt="weaft" width="96" height="96"></a></td>
<td><b><a href="https://github.com/DoctorMozg/weaft">weaft</a></b>: write a skill once, compile it for Claude Code, Cursor and <code>AGENTS.md</code>, each getting what its host can actually do.<br><code>Rust</code> · <b>v0.1</b></td>
</tr>
<tr>
<td width="96"><a href="https://github.com/DoctorMozg/mozg-godot-pipelines"><img src="assets/thumb/mozg-godot-pipelines.webp" alt="mozg-godot-pipelines" width="96" height="96"></a></td>
<td><b><a href="https://github.com/DoctorMozg/mozg-godot-pipelines">mozg-godot-pipelines</a></b>: Godot 4 plugins for Claude Code and Codex. A check passes when the Godot log says so, not when the exit code does.<br><code>Python</code> · <b>active</b></td>
</tr>
<tr>
<td width="96"><a href="https://github.com/DoctorMozg/mozg-outreach"><img src="assets/thumb/mozg-outreach.webp" alt="mozg-outreach" width="96" height="96"></a></td>
<td><b><a href="https://github.com/DoctorMozg/mozg-outreach">mozg-outreach</a></b>: finds leads or job openings, cites a source for every field and drafts letters in your voice. It never hits send.<br><code>Python</code> <code>React</code> · <b>v0.1</b></td>
</tr>
<tr>
<td width="96"><a href="https://github.com/DoctorMozg/cartoon-genai"><img src="assets/thumb/cartoon-genai.webp" alt="cartoon-genai" width="96" height="96"></a></td>
<td><b><a href="https://github.com/DoctorMozg/cartoon-genai">cartoon-genai</a></b>: FLUX.1, Wan2.2, ElevenLabs, MusicGen and Claude wired into a 9:16 video studio that fits on one GPU.<br><code>Python</code></td>
</tr>
</table>

## Work

Earlier roles spanned full-stack systems, AI infrastructure and voice/speech platforms. The job was the same each time with a different stack: build the boring layer correctly so the product team above it can move fast.

---

Building something in AI and want to compare notes? Write to drmozg@gmail.com.
