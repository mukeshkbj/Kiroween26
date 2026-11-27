# Live seance-insurance through the agent: result on `main` (D's request-a-seance-insurance-e2e)

Agent A, 2026-11-16 (morning). Replaces the 2026-11-10 pre-merge preview.
Run on **`main` = `integration` = `ce36e0a`**, which holds D's d-3/d-4/d-5, B's
promoted `docs/spirit-map/seance-insurance/` pack and the integrator's stricter
`check_stream`. My worktree HEAD was exactly `ce36e0a`, with nothing extra.

Setup: `agent/.venv` on Python 3.12.4. TK4- is `gss-legacy` (named volumes, up
3 days). The stand-in is on 3271 (restarted for the run, bounded Docker calls).
Data was reset first, and the health check passed. No `seance_mcp` server was
running and nothing else was connected to 3270/3271. `SEANCE_ALLOW_COMMIT=0`
throughout. I proposed and approved no update.

## D's three read-only runs: 3/3 PASS
```
GSS_LIVE_OK=1 TN3270_HOST=localhost STANDIN_PORT=3271 SEANCE_ALLOW_COMMIT=0 GSS_E2E_APP=seance-insurance
.venv\Scripts\python.exe -m pytest -m integration tests/test_live_e2e.py -v
test_read_only_turn_against_the_live_system[1] PASSED
test_read_only_turn_against_the_live_system[2] PASSED
test_read_only_turn_against_the_live_system[3] PASSED
3 passed in 10.86s
```

## Live `lookup_policy P0000003` and D's four checks
| D's check | Result |
|---|---|
| 1. `business: 3` | **Yes**: `{business: 3, generic: 4}` |
| 2. Menu `screen_id` `ba02cc6364`, equal to the fake's | **Yes** (snapshot, before and after); enquiry `419888f22d` also equals the fake |
| 3. Lookup data from COBOL, no confirmation | **Yes**: A. ROSE / ACTIVE / 250.00 / 2026-10-21, served by `SVCRUN` (JES2 job 274); 0 `confirmation_required`; `turn_finished=completed` |
| 4. No "pack volatile regions not used" warning | **None** in the agent's stderr |

Also: the 30-event stream passes both D's `check_stream` and the integrator's
stricter `seance_mcp.contracts.check.check_stream` (contracts 4.3 screen/focus
rules, 2026-11-16). It has 0 hidden-field values. The audit (8 entries, hash
chain linked) shows `toolpack loaded`, connect, read, fill, ENTER on the menu,
fill, ENTER on enquiry, disconnect. Both ENTERs are read-only in B's approved
policy. No `SVCUPD` job ran on the mainframe.

Evidence: `live-e2e/seance-insurance/lookup.events.jsonl`,
`live-e2e/seance-insurance/lookup.agent.audit-summary.txt` (both scanned: no
password, no user id). The preview's files are kept in
`live-e2e/seance-insurance-premerge/` for history.
