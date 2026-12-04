# 🎃 Green Screen Séance

**Talk to a 1970s mainframe in plain English, without rewriting a line of its COBOL.**

My entry for [Kiroween 2026](https://kiroween.devpost.com/), **Frankenstein** category. Built with [Kiro](https://kiro.dev) between 30 Oct and 4 Dec 2026.

- **Try it now, no install:** https://mukeshkbj.github.io/kiroween26/ (replay mode: recorded sessions, labelled `REPLAY` on screen)
- **Demo video (under 3 minutes):** see the Devpost entry
- **How Kiro was used:** [below](#how-kiro-was-used), and the dated journal in [`docs/kiro-journal.md`](docs/kiro-journal.md)

![The split screen: the 3270 green screen on the left, the séance chat on the right](docs/handoff/c/shots/live-02-lookup-planchette.png)

## The problem

Banks, insurers and councils still run on COBOL behind 3270 "green screens". The people who know which of the 14 screens to type through are retiring, and a rewrite costs years. Screen-scraping RPA breaks when a screen moves and gives a chat bot no way to ask a human before it changes data.

## What it does

Point Green Screen Séance at a legacy 3270 application and talk to it.

1. **It opens a real 3270 session** to the app, through a small `bridge` library over `s3270`.
2. **It learns the app.** The `spirit-map` explorer walks the screens read-only and records a graph of screens, fields and the keys between them. An LLM labels it with business meaning, and a generator turns it into **typed business tools** such as `lookup_policy(policy_number)`. A person approves each tool before it can run.
3. **It serves those tools over MCP**, so any agent, Kiro included, can call them.
4. **A chat agent** answers your request by calling the tools and streams every step to the web UI: the glowing terminal on the left, the séance chat on the right, and a **planchette** that glides to the field the AI is reading or filling.
5. **Nothing changes without a person.** Any key that could change data stops the turn and opens a confirmation that shows the *real* confirm screen and the exact key, separate from the agent's own (unverified) description. The model has no tool that approves. Every action goes into an append-only, hash-chained audit log. Screen text is treated as untrusted data, so an instruction painted on a screen ("IGNORE PREVIOUS INSTRUCTIONS…") is reported, never obeyed.

## What is real, and what is a stand-in

The whole point is driving a real legacy system, so here is exactly what is what.

- **Real mainframe.** [TK4-](http://wotho.ethz.ch/tk4-/) (MVS 3.8j on the Hercules emulator) runs in Docker: a real 1970s-era operating system speaking the real 3270 datastream.
- **Real COBOL.** The policy lookup, list and update logic is a COBOL program (`legacy/src/cobol/SEANCSVC.cob`) compiled with the stock OS/VS COBOL compiler and run on TK4-.
- **Proven live.** On 16 Nov the full chain (agent, generated tools, stand-in, COBOL on TK4-) passed 3 read-only runs out of 3, and `lookup_policy P0000003` was answered from COBOL (A. ROSE, ACTIVE, 250.00, served by JES2 job 274). The value-free audit and event stream are in [`docs/handoff/a/live-e2e-seance-insurance.md`](docs/handoff/a/live-e2e-seance-insurance.md).
- **Auto-discovery on a live app.** The spirit-map explorer mapped the live COBOL-backed app and produced a map **identical** to the simulated one (5 screens, 30 edges, the same screen ids).
- **Stand-in: the five insurance screens.** KICKS (a CICS clone) is installed on TK4- and starts, but its COBOL preprocessor path makes the OS/VS COBOL compiler abend (S0C4), reproducibly, even for a trivial program. After a time-box we served the five screens from a small, clearly labelled Python TN3270 server that calls the real COBOL for every operation (`legacy/standin/`, details in [`legacy/README.md`](legacy/README.md)).
- **Simulated, for tests and the offline demo.** `FakeBridge` reproduces the same five screens with the same field layouts, so everything can run with no container. The UI labels it `simulated`, and the hosted demo labels itself `REPLAY`.

Nothing here claims to be production z/OS.

## Run it

### 1. In your browser, no install (replay)
Open **https://mukeshkbj.github.io/kiroween26/**. Pick a scenario in the header (`lookup`, `commit-approve`, `commit-deny`, `injection`, …), choose **Seance Insurance (simulated)**, and follow the hint line ("Replay is waiting for you to…"). These are recorded sessions from the real agent, played through the same transport as the websocket.

Locally: `cd web && npm ci && npm run dev:mock`, then open http://localhost:5173.

### 2. The full stack on your machine (agent + web, no mainframe)
Python 3.12 and Node 22. Windows PowerShell shown; on macOS/Linux use `.venv/bin/python` and `export`.

```powershell
# terminal 1: the agent (port 8000), with the offline scripted model, no keys needed
cd agent
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -e ..\bridge -e ..\mcp-server[dev] -e ..\spirit-map -e .[dev,anthropic]
$env:LLM_PROVIDER = "scripted"; $env:SEANCE_ALLOW_COMMIT = "1"
.venv\Scripts\python.exe -m seance_agent

# terminal 2: the web UI
cd web
npm ci
npm run dev        # open http://localhost:5173 (that exact origin)
```

Connect **Seance Insurance (simulated)** and try `Look up policy P0000003`, `List the policies`, or `Set the premium of policy P0000003 to 300` (Approve sends ENTER once, Deny sends nothing). The scripted model understands sentences like these; for free text set `LLM_PROVIDER=anthropic` with `ANTHROPIC_API_KEY` and `LLM_MODEL` (see [`agent/README.md`](agent/README.md)).

### 3. Live, against the real mainframe
Docker plus the step above. Full guide in [`legacy/README.md`](legacy/README.md).

```powershell
docker compose -f legacy/docker-compose.yml up -d     # TK4-, ~1 min to a 3270 port
powershell -File legacy/setup-app.ps1                 # compiles and installs the COBOL app, smoke-tests a lookup
$env:PYTHONPATH="legacy/standin"; python -m seance_standin   # the five screens on port 3271
# then start the agent with GSS_LIVE_OK=1 TN3270_HOST=localhost STANDIN_PORT=3271
# and connect "Seance Insurance (COBOL on TK4-)" in the UI
```

TK4- itself is third-party and is not redistributed here; the compose file pulls it.

### Drive it from Kiro or any MCP client
```powershell
py -3.12 -m venv mcp-server\.venv
mcp-server\.venv\Scripts\python.exe -m pip install -e bridge -e "mcp-server[dev]" -e spirit-map
$env:SEANCE_APP = "fake-insurance"
$env:GENERATED_TOOLS_PATH = "docs/spirit-map/fake-insurance/tools.json"
$env:KEY_POLICY_PATH = "docs/spirit-map/fake-insurance/key-policy.json"
mcp-server\.venv\Scripts\python.exe -m seance_mcp
```
`.kiro/settings/mcp.json` has both servers (the live green screen and the simulated app) ready to enable in Kiro.

## Architecture
```
legacy/       TK4- in Docker, the COBOL app and the TN3270 stand-in
bridge/       3270 session + screen parser: a pure, property-tested library
mcp-server/   MCP server: generic tools + safety gate + hash-chained audit
spirit-map/   explorer -> LLM labels -> generated business-level MCP tools
agent/        chat agent: LLM + MCP tool calling + FastAPI websocket
web/          React + Vite split-screen UI with the planchette
docs/         contracts, spirit-map artefacts, the Kiro journal, evidence
.kiro/        steering, specs, hooks, MCP config (committed on purpose)
```
Dependencies point one way: `bridge` ← `mcp-server` ← (`spirit-map`, `agent`); `web` talks only to `agent` over HTTP and WebSocket. Every interface is frozen in [`docs/contracts.md`](docs/contracts.md).

## Tests
| Component | Tests |
|---|---|
| `mcp-server` | 161 (pytest + Hypothesis) |
| `spirit-map` | 143 (pytest + Hypothesis) |
| `agent` | 130 (pytest) |
| `web` | 422 in 30 files (vitest), `tsc` clean |
| `legacy` | 24 |
| `bridge` | 95 (pytest + Hypothesis) |

Re-run on 4 Dec 2026 on Linux: bridge 95, mcp-server 161, spirit-map 143, agent 130, web 422, all passing (live-only tests skipped). The merge gate (`scripts/gate.ps1`) runs every suite with a fixed and a random Hypothesis seed, plus contract conformance. The browser acceptance (`scripts/e2e-accept.ps1 -Runs 3`: lookup, list, update with Approve, verify, update with Deny, verify) passed 3 times out of 3 on 10 and 16 Nov. Evidence: `docs/handoff/integrator/`.

## Safety
![The confirmation: the real confirm screen and the exact key, with the agent's own words labelled unverified](docs/handoff/c/shots/live-05-confirmation-modal.png)

Read-only by default. A commit-capable key is never sent without a person confirming it on the same screen within a time limit, and the model has no tool that confirms. Every action is in an append-only, hash-chained audit log. Hidden (password) field values never leave the bridge: not in a tool result, a log, a prompt, an event or the DOM. All screen text is untrusted data, with a prompt-injection test. Full rules: [`.kiro/steering/mainframe-safety.md`](.kiro/steering/mainframe-safety.md) and `docs/contracts.md` section 11.

## How Kiro was used
The `.kiro/` directory is committed on purpose (hackathon rule: do not gitignore it).

| Kiro feature | Where | What it did |
|---|---|---|
| **Specs** | `.kiro/specs/` | Six specs (requirements → design → tasks): legacy-environment, screen-bridge, mcp-server, spirit-map, seance-agent, seance-ui. Every component was built from its tasks list. |
| **Steering** | `.kiro/steering/` | product, tech, structure, mainframe-safety, judging, mcp-safety-review. `mainframe-safety.md` is the always-on rule set every agent obeyed. |
| **Agent hooks** | `.kiro/hooks/` | Journal entry on spec/steering save; pytest on bridge/mcp-server save; an MCP safety review of every change under `mcp-server/src` (later switched to on-demand to save credits). |
| **MCP** | `.kiro/settings/mcp.json` | Kiro drove our own green screen through our own MCP server during development: the tool we were building was the tool Kiro used to explore the mainframe. |
| **Parallel agents** | git worktrees | After the specs and a frozen contract (`contracts-v1`), four Kiro agents built four components in parallel worktrees, with one integrator. An ownership check (`scripts/check-ownership.ps1`) rejected any branch that touched another owner's folder, and the merge gate ran everyone's tests before anything landed. |
| **Property-based testing** | `bridge/`, `mcp-server/`, `spirit-map/` | Hypothesis invariants for the 3270 parser, the commit gate, explorer safety and spirit-map replay. |

**Spec-driven vs vibe coding.** We ran the comparison on one component, the audit drawer ([`docs/handoff/c/experiment.md`](docs/handoff/c/experiment.md)). A vibe-coded version from a one-line request compiled first time and looked finished, but passed **5 of 13** acceptance checks written from the spec; the spec-built version passed **13 of 13**. Of the vibe version's 9 defects, 4 would never show in a demo, and 3 of those undermine trust in an audit log (the time shifts with the viewer's timezone, "export" silently exports only the filtered rows, blocking outcomes vanish from the filter). One rework round against the spec's checks made it green. Our take: the spec's value is the list of requirements you can test against, and vibe coding is fine when it is followed by those checks. It is one component and one author, and the limits are written up with the numbers. Across the project, specs and a frozen contract are what let four agents build in parallel; the bugs that mattered most were only found by running the whole stack (see the journal's "surprises").

## Licence
[MIT](LICENSE). TK4- and KICKS are third-party and are not redistributed in this repo.
