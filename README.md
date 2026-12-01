# Exit Radar Brief

A research agent for tokenized stocks on Base, answering one question:
**can you get out, at what proven price?**

Submission for **Base Stocks Maxxing** — track **Agentic Stock Finance**,
stage **Prototype**, entry type **Build New**. A daily read-only brief over
415 tokenized-stock symbols. No execution, no signals, no profit promises.

- Live brief: https://exit-radar-brief.rwnliwan.workers.dev
- Daily manifests: `out/daily_manifest_YYYY-MM-DD_attempt1.json`
- Demo video + X post: linked from the submission form (field 13).

## What it does

Every day (23:00 WITA) the agent ingests public data for 415 tokenized
stocks, validates it, assesses exit conditions on Base DEXs, and decides per
token: **WATCH** (worth a closer look, with simulated exit evidence),
**ABSTAIN** (not enough evidence to say anything), or **PAPER_PROPOSAL**
(a paper portfolio proposal — currently unreachable by design, see below).

The differentiator is the exit question. Most agents build a basket; this one
asks whether you can sell, and at what price you can prove. A simulated
on-chain quote is not a firm quote, and the brief says so.

## Current status (verified 1 Dec 2026)

| Item | Value |
|---|---|
| Symbols covered | 415 (Coinbase tokenized-stock universe) |
| Daily run | 26 Nov: 415/415 snapshots, verifier 24/24 PASS |
| Daily run | 27 Nov: 415/415 snapshots, verifier 24/24 PASS |
| Daily run | 28 Nov: 415/415 snapshots, verifier 24/24 PASS |
| Daily run | 29 Nov: 415/415 snapshots, verifier 24/24 PASS |
| Daily run | 30 Nov: 415/415 snapshots, verifier 24/24 PASS |
| Decisions (26, 27, 30 Nov) | ABSTAIN 405 / WATCH 10 / PAPER_PROPOSAL 0 |
| Decisions (28, 29 Nov) | ABSTAIN 406 / WATCH 9 / PAPER_PROPOSAL 0 |
| Gate | **29/29 PASS** (`python3 gate.py`, re-run 1 Dec 2026, see `out/gate_results.json`) |
| Firm quotes | **0 of 5 vendors tested** (KyberSwap, Odos, Uniswap, 0x, 1inch) |
| WATCH tokens (30 Nov, 10) | AAPLc, AMZNc, ANTc, GOOGLc, METAc, MSFTc, MSTRc, NVDAc, SNDKc, SPCXc |
| Simulated exit evidence | NVDAc median $150.225, AAPLc median $355.98 (live run 30 Nov, on-chain simulation, not firm) |
| Kill-switch checkpoint | 30 Nov 2026 (5 criteria; see `docs/killswitch-checklist-2026-11-24.md`) |
| Kill-switch outcome (30 Nov) | Criterion 1: 5/5 days (415/415 each day, verifier 24/24). Firm quotes: 0 of 5 vendors. Decision: daily-brief-only locked; FIRM path continues as a bonus to 12 Dec. |

25 Nov was a partial run (326/415 snapshots, all ABSTAIN) and is not counted
as a full day. The counted streak is 26–30 Nov; the checkpoint is 30 Nov.

**Why 0 PAPER_PROPOSAL:** `PAPER_PROPOSALS_ENABLED = False` — the proposal
gate is off by design. A proposal is only reachable with a **firm** quote
(a signed, executable commitment), and there are 0 firm quotes so far. The
two WATCH tokens with simulated exit evidence (NVDAc, AAPLc) are held at
WATCH, not proposed, because a simulation is not a firm quote. This is a
deliberate honesty constraint, not a bug.

**Why 405 ABSTAIN (26, 27, 30 Nov):** 398 tokens lack both sufficient cross-venue coverage
and a valid reference price, 4 lack a valid reference only, 3 lack coverage
only. On 28–29 Nov the count was 406 (28 Nov: 399 both + 4 coverage-only + 3
reference-only; 29 Nov: 398 both + 4 coverage-only + 4 reference-only).
The agent abstains rather than guessing.

## What was built during the Quest (and what was not)

This repo was split out on **23 Nov 2026** from
`rwnliwan/radar-tokenized-stocks` so the Base prototype lives in its own
repo. **Everything in this repo — the prototype, the daily brief, the gate,
the manifests, the submission site — was built during the Base Stocks
Maxxing Quest period (5 Nov – 12 Dec 2026).**

The separate live product **radar.omdanny.site** ("Exit Radar", 44 tickers)
is an earlier, different product. It is **not** part of this submission: no
code, data, or branding from it is submitted here, and the submission site
links to this repo only.

## Reproduce it

Requirements: Python 3.10+ (tested on 3.10 and 3.12), **stdlib only** — no
`pip install`, no third-party dependencies, no API key. All endpoints are
public and read-only.

```bash
# One live pass for NVDAc + AAPLc (fetches public data right now)
python3 run.py

# One token only
python3 run.py --token NVDAc

# Replay a saved snapshot (TEST/REPLAY mode, no fetch)
python3 run.py --replay fixtures/snapshot_live_20261122_NVDAc.json

# The gate: 29 checks, must be 29/29 PASS
python3 gate.py

# Verify the daily runs (24 checks per day)
python3 verify_daily_runs.py

# The daily run (cron, 23:00 WITA)
bash run_daily.sh
```

Output goes to `out/` (local only, except the daily manifests and gate
results, which are committed as evidence):

| File | Contents |
|---|---|
| `out/daily_manifest_YYYY-MM-DD_attempt1.json` | Daily brief: per-token decisions + summary (committed) |
| `out/gate_results.json` | Gate results (committed) |
| `out/snapshot_<symbol>_<id>.json` | Public snapshot (local only) |
| `out/decision_<symbol>_<id>.json` | Policy decision + reasons (local only) |
| `out/paper_record_<symbol>_<id>.json` | Paper record + underlying snapshot (local only) |
| `out/alert_<id>.json` | Alert payload, only when a new alert fires (local only) |

Per-token snapshots/decisions/paper records are **not** committed — they are
local run artifacts. The daily manifest is the committed, verifiable record.

What the verifier checks (24 checks per day, `verify_daily_runs.py`):
manifest structure and integrity — schema, hashes, run times, session
window, per-token presence. It does **not** recompute decisions, medians, or
prices from raw inputs: full recomputation needs the per-token snapshots,
which are local-only and not committed. (Scope narrowed 1 Dec 2026 after the
Instinct audit: a tampered manifest with all 415 decisions replaced still
passed 24/24 — the verifier proves the record is intact, not that the
decisions are correct.)

## File structure

| Path | Role |
|---|---|
| `config.py` | Token identity, public endpoints, experiment version, policy thresholds |
| `adapter.py` | Read-only public-data adapter (Coinbase, DexScreener, GeckoTerminal, Hyperliquid) |
| `pipeline.py` | Ingest → validate → assess → decide → explain → alert → paper record |
| `run.py` | Live / replay runner |
| `run_daily.sh` | Daily-run wrapper (cron 23:00 WITA) |
| `gate.py` | 29 gate checks (policy, quoter, coverage, dedup, manifest verification, gate integrity) |
| `verify_daily_runs.py` | Verifies each daily run (24 checks per day) |
| `probe_firm_quotes.py` | Firm-quote probes, no key (KyberSwap, Odos, Uniswap) |
| `probe_firm_quotes_keyed.py` | Firm-quote probes, keyed (0x, 1inch) |
| `capture_evidence.py` | Raw evidence capture + manifest hash (manual, not part of the gate) |
| `capture_rpc_evidence.py` | RPC transcript capture (raw eth_call + block + calldata) |
| `fixtures/` | Live snapshot 22 Nov 2026 + 5 controlled test fixtures |
| `evidence/` | Raw public-source responses + `manifest.json` + `rpc/` (eth_call transcripts) |
| `out/` | Output (daily manifests + gate results committed; per-token artifacts local) |
| `docs/` | Decision memos, kill-switch checklist, firm-quote definition, audit history |
| `submit-prep/` | Submission form draft, X post draft, demo-video script, review brief |
| `DESIGN.md` | Design note (flow, data mapping, policy, thresholds, coverage, assumptions) |
| `DECISION_MEMO.md` | Decision memo (pass/fail/unknown, remaining work, limited GO or STOP) |

## Honest limits

- **0 firm quotes.** Every sell quote so far is an on-chain *simulation*
  (eth_call pinned to one block, deterministic from pool state), not a
  signed executable commitment. The brief labels it as such.
- **Only 2 tokens have simulated exit evidence** (NVDAc, AAPLc). The other
  405 abstain. The brief does not pretend otherwise.
- **Uniswap V4 pools are not counted in coverage** — the code classifies V4
  poolIds (canonical path; gate `s1c_v4_canonical_identity` 46/46) and
  verifies them on-chain via StateView, but verification currently fails
  (`http_400`), so V4 pools are rejected as `v4_onchain_unverified`.
  Counted V4 = 0 in every manifest 26–30 Nov. 10 NVDAc pools in the
  30 Nov manifest are V4 (rejected as `v4_onchain_unverified`).
  Material V4 NVDAc/USDC liquidity was ~$92k in the 22 Nov evidence
  (2 pools). A documented limitation, not a bug. (Corrected
  1 Dec 2026: the earlier text said V4 was rejected as `invalid_address` —
  that reason is stale; the count was ~11, corrected to 10 from the
  30 Nov manifest; the ~$130k liquidity figure was wrong — that pool
  is BLUECHIP/NVDAc with NVDAc as the quote token, not a NVDAc/USDC
  observation — corrected to ~$92k.)
- **Thresholds are experimental, not calibrated.** Passing technical tests
  is not evidence of predictive quality or profit.
- **No execution, no wallet, no private key.** The Sepolia hash registry is
  design only (`DESIGN.md` §8). Nothing is deployed and no transaction is
  sent.
- **No profit promises.** Nothing in this repo, the brief, or the site
  claims a return.

## History (condensed)

- **22 Nov 2026** — Live run v0.3.3: NVDAc → WATCH (median $132.82),
  AAPLc → WATCH (median $349.565). Quoter v0.3.2 (re-audit v7, 9.5/10,
  no new must-fix). RPC replay byte-exact (18/18 transcripts).
- **23 Nov 2026** — Repo split out from radar-tokenized-stocks. v0.3.3
  fixes M1–M3 (TickMath constant, probe must succeed, factory stored).
- **24 Nov 2026** — Re-audit Instinct, 8.5/10, 2 must-fix, both fixed and
  committed the same day. Gate 27/27.
- **25–27 Nov 2026** — Daily brief runs begin (25 Nov partial; 26–27 Nov
  full, 415/415, 24/24 verify PASS). Gate re-run 29/29.
- **28–30 Nov 2026** — Daily brief runs continue (28–29 Nov: 415/415,
  ABSTAIN 406 / WATCH 9; 30 Nov: 415/415, ABSTAIN 405 / WATCH 10; verifier
  24/24 each day). 30 Nov kill-switch checkpoint: daily-brief-only locked;
  FIRM path continues as a bonus to 12 Dec.
- **1 Dec 2026** — Audit (Instinct) as a read-only
  research prototype; chief cross-check verified the findings
  (`instinct-audit-crosscheck-2026-12-01.md`). Fixes applied: daily
  manifests 28–30 Nov published, freshness label on the site (amber stale
  warning when the brief is ≥2 days old), V4 wording corrected, proxy gate
  test fixed, LICENSE copyright corrected to Septian Panjaya. Re-audit
  (Instinct, 1 Dec, after the fixes).
- **1 Dec 2026 (follow-up)** — Second Instinct audit, 6 findings: score
  removed from the site (circular in judges' eyes), "independent" label
  dropped from the cross-check, exit-evidence table refreshed to the
  30 Nov run (NVDAc $150.225, AAPLc $355.98), per-token snapshots for the
  30 Nov manifest committed (415 files), V4 count corrected to 10
  (30 Nov manifest).
- **1 Dec 2026 (round 3)** — Third Instinct audit: clean for submission,
  no must-fix. Remaining minors fixed: audit scores removed from this
  changelog; V4 liquidity corrected ~$130k → ~$92k (22 Nov evidence,
  2 pools). Stale-warning ≥2 days and the midnight cron are verified
  tomorrow (1 Dec manifest push-check 2 Dec 08:49).
- **28 Nov 2026** — Submission path chosen: daily brief + read-only
  prototype. Project named **Exit Radar Brief**. Submission site live
  (redesign v2, OG tags, polish).

Full audit history: `docs/DECISION_MEMO-v0.3.3.md`,
`docs/DECISION_MEMO-v0.3.1.md`, `docs/README-v0.3.3.md`,
`docs/README-v0.3.1.md`, `docs/validasi-base-instinct.md`.

## License

MIT — see `LICENSE`.
