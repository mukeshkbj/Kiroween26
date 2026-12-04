# Submission readiness review, 2026-11-16 (Agent A)

Reviewed `main` = `ce36e0a` (deadline 4 Dec). The review was read-only outside
my paths; nothing of anyone else's was edited. Each item names its owner.

## Verdict
**The engineering is ready; the submission package is not.** All four
components are on `main`. The gate is green (integrator, both seeds). Browser
acceptance passed 3/3 on the fake app. The live chain (agent + B's generated
tools + stand-in + real COBOL on TK4-) passed 3/3 read-only today, plus a live
lookup. Still missing for submission: an up-to-date README with a working run
guide, a live demo-path proof at the "3 times in a row" bar, and the user's
deliverables (video, Kiro write-up).

## Checked and OK
| Check | Result |
|---|---|
| Open-source licence | MIT, `LICENSE` at the root |
| `.kiro/` committed | 28 files (6 steering, 18 spec, 3 hooks, 1 settings); not ignored |
| Secrets in tracked files on `main` | none: no MVS password, `sk-ant-` key, `AKIA` id or private key; no `.env` tracked |
| Repo hygiene | no scratch/log/tgz/node_modules tracked; the largest blob is a 272 KB screenshot; `legacy/backup/` is ignored |
| Gate | green per `status-2026-11-16`; mine today: `legacy,contracts` ok |
| Live, through the agent | `seance-insurance` 3/3 + live `lookup_policy` from COBOL, on `main` itself (`live-e2e-seance-insurance.md`) |
| Live mainframe health | named volumes; survived an unclean Docker stop with 45/45 catalog entries intact; health check, parity and demo path 3x OK |
| Safety evidence | every live audit committed as a value-free summary with the hash chain checked; no update ever sent without a person |

## Must fix before submission (priority order)
1. **README is out of date** (integrator). Line 5 says "parallel build in
   progress"; line 60 says "Run it ... Coming soon". A judge's first try must
   work. Minimum content: fake mode in a few commands; live mode (Docker TK4-,
   `legacy/setup-app.ps1`, the stand-in, the agent, the web UI); test counts.
2. **No one-command run** (tech.md promises "`docker-compose` to run everything
   locally with one command"). Only `legacy/docker-compose.yml` exists, and it
   covers TK4- only. **The stand-in is mine and is not containerised.** It runs
   as a foreground Python process, and it died with the IDE session twice
   (caught by pre-flight both times). Offer: I make it a compose service. It
   would talk to TK4- over the compose network (console `legacy:8038`) and the
   shared named volumes (`gss-jcl`, `gss-prt`), not through `docker exec`, so
   it needs no Docker socket. The agent and web need their own services from
   D/C or the integrator. Effort for my part: about half a day plus a
   re-verification (parity, demo 3x).
3. **Live demo path not proven at the bar** (user decision, then A). The
   product rule is "works three times in a row". The integrator's 3/3 is on
   the fake app. C's `request-a-live-demo-path.md` runs the browser
   conversation live. Its prerequisites B-1, D-1 and unique ids are all on
   `main`. **It makes one approved update per run** (premium of P0000003) on the
   live system, and the integrator says to ask the user first. I am ready to
   run it 3x with `legacy/reset-data.ps1` before and after each run. Two small
   gaps: `live.mjs` has no `--app` option (I would change one selector in a
   scratch copy, not in `web/`), and `web/node_modules` is not installed in my
   worktree yet.
4. **Real-vs-stand-in wording** (integrator, README lines 20-29). Mostly
   accurate. Two corrections keep it honest:
   - "Getting KICKS installed ... taken as a no-go": KICKS *was* installed and
     starts with its banner. The no-go was the KICKS **COBOL compiler abend
     (S0C4)**, reproducible even for a trivial program (`legacy/README.md`).
   - "the spirit-map explorer also maps [the TK4- built-ins] - proving
     auto-discovery works on a real 3270 app": the tk4-builtins map is only
     **partial** (`halted ambiguous_ack` at the blank VTAM screens; there is no
     complete `docs/spirit-map/tk4-builtins/spirit-map.json` on `main`). The
     strong, true claim is different: the live exploration of the COBOL-backed
     app produced a map **identical** to the fake's (5 screens, 30 edges), and
     its live `screen_id`s equal the fake's on all 5 screens.

## Should fix
5. **B's tk4-builtins follow-ups** (B). From my second run
   (`response-b-tk4-second-live-run.md`):
   - The seed's `volatile` never reaches the bridge (`__main__._port` ignores
     `seed.volatile`).
   - `start_recipe: ["CLEAR"]` is still missing, so replay fails `not_at_home`
     after an IPL.
   - The stall node `n_be4412fa93` should be denied.
   With those done, I can produce a complete tk4-builtins map, which would make
   claim 4 true as written.
6. **tech.md drift** (integrator). It lists `py3270` as the 3270 library; the
   code drives `s3270` directly through `seance_bridge.session` (no `py3270`
   import anywhere). Correct the doc rather than the code.
7. **A password in early git history** (user decision). `spike/screen_probe.py`
   in `ed7aed2` (30 Oct, before the safety rules) typed the HERC01 password. It
   was removed in `471b8a1` and is not on `main`. It is TK4-'s widely published
   default for a local VM with no external exposure, so the risk is low.
   Options: (a) accept it and change HERC01's password on the local TK4- (then
   update `legacy/.env`); (b) rewrite history, which needs a force-push and
   breaks every worktree, so I do not recommend it. My suggestion: (a), or
   simply leave it, and say so in the README's safety section if asked.

## User deliverables (no agent can do these)
- Demo video. The spine the integrator proposes is right. The **live COBOL
  proof shot** exists: the lookup of P0000003 on `main`. Decide live vs
  recorded; if live, item 3 first.
- "How Kiro was used" / spec-driven vs vibe comparison (C's 8.2 experiment
  write-up is source material), and the blog post.
- Manual accessibility pass (seance-ui 6.5).

## Agent status today
- **A:** live seance-insurance run on `main` done. Waiting: the user's OK for
  C's live demo (3), and whether to containerise the stand-in (2).
- **B:** items in 5.
- **C:** nothing to build. The live demo needs A (3).
- **D:** queue empty.
- **Integrator:** items 1, 2 (compose for agent/web), 4 and 6.
