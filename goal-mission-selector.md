# `/goal` Mission Selector — 100x Consulting (Staged Output)

## Context

The user is the Integrator at 100x Consulting LLC. They've built internal
Claude Code pipelines (ship.md orchestrator, verify-app/code-review subagents,
full-auto on low-blast dashboards, supervised mode on MdM8) and want three
paste-ready `/goal` commands to launch today across MM Hub (Metric Marine),
MdM8.ai (DoctorBot SMS), and PIP dashboards. Selection optimizes:

```
( leverage × parallelizable autonomy × artifact durability )
─────────────────────────────────────────────────────────────
( intervention frequency × blast radius if wrong )
```

**Visibility caveat (read first):** This session runs in an empty TestMac repo
(zero commits, no files, remote = `inchane22/TestMac` via local proxy). I have
**zero direct visibility** into MM Hub, MdM8, or PIP repos. Every concrete
claim about their state — file paths, test commands, framework choices — is
tagged **L** confidence and must be validated via the pre-flight checklist
before launching the corresponding `/goal`. I refuse to fabricate paths.

The plan file *is* the deliverable; the user's prompt specified the exact
output structure and asked for paste-ready commands.

---

## Phase 1 — Portfolio Audit

| # | Workstream | Tag | One-liner |
|---|---|---|---|
| 1 | MM Hub — Gorgias dashboard: new metric card + filter | ⚡ | Additive UI on internal analytics; verifiable via snapshot/test count |
| 2 | MM Hub — BC/MQTT read-only consumer prototype | ⚡ | Pre-revenue, sandbox-only; spec is fuzzy |
| 3 | MdM8 — Offline SMS prompt evaluation harness (no Twilio send) | ⚡ | Compounds on every future prompt change; doesn't touch live flow |
| 4 | MdM8 — Supabase RLS policy audit + regression fixtures | ⚡🚨 | High value, schema-adjacent; risky if mis-applied |
| 5 | MdM8 — Live Twilio A2P SMS copy/flow change | 🪨🚨 | Customer-facing, judgment-heavy; **bad /goal fit** |
| 6 | PIP — License Manager: cost simulator scenario expansion + tests | ⚡ | CRUD-shaped, internal, evidence-friendly |
| 7 | PIP — P&L dashboard: quarterly view + variance flag | ⚡ | Fine, but #6 unblocks pricing decisions sooner |
| 8 | TestMac (this repo) — scaffold reusable `.claude/` cmds + subagents for client repos | ⚡ | Meta-leverage; lower urgency than billable client work |

**Three winners:** #1 (MM Hub) · #6 (PIP License Manager) · #3 (MdM8 evals harness — **the asymmetric bet**, see below).

**Rejected with reason:**
- **#5 (MdM8 live SMS):** Customer-facing + spec ambiguity → evaluator can't verify "good copy change" from transcript. Belongs in a manual supervised session.
- **#4 (Supabase RLS audit):** High schema blast radius; one misfire risks data exposure. Run synchronously with you in the loop, not autonomously.
- **#2 (BC/MQTT):** Spec too thin; autonomy collapses into wandering. Park until product spec lands.
- **#7 (PIP P&L):** Solid backup, but #6 has higher leverage on a pending decision (pricing/cost modeling).
- **#8 (TestMac scaffold):** High durability, but consulting cash-flow beats internal infra this week. Queue for next batch.

**Tier diversification:** All three winners are ⚡-leaning because the leverage formula explicitly penalizes intervention frequency and blast radius. Genuine 🚨 work was deliberately excluded — that's what your supervised single-session pattern is for. Diversification across **client surfaces** (MM Hub / PIP / MdM8) and **artifact types** (UI feature / CRUD scenario / test infrastructure) is the actual hedge.

---

## Phase 2 — Three `/goal` Recommendations

### ─────────────────────────────────────────────
### GOAL 1 · MM Hub — Add Gorgias "first response time by tag" metric card + tag filter
### ─────────────────────────────────────────────

```
Repo / worktree:   ../mm-hub.wt-frt-tag   (worktree off main)
Blast radius:      Low — additive UI on internal analytics dashboard, no schema or webhook changes
Expected runtime:  ~12–18 turns ≈ 25–35 min
Asymmetric bet:    Modest. Upside = a metric Metric Marine asks for monthly is now self-serve. Downside = wasted 30 min if dashboard test harness is weaker than assumed.
```

**Why this over alternatives:**
Lowest-friction billable artifact in the portfolio. Pattern-matches existing chart code, so Claude can mostly imitate. Ship today, invoice this week. 2nd-order: the "tag filter" pattern, once added, unlocks 3–4 follow-on metrics without re-architecting.

**────── /goal directive (paste verbatim) ──────**

```
/goal Add a "First Response Time by Tag" metric card to the Gorgias analytics dashboard, plus a tag-filter control that scopes ALL existing cards on the page to the selected tag(s). Done = card renders real data, filter wires through, all existing tests pass, one new test covers the new card.

Prove completion by surfacing the following in the transcript:
  1. Output of the project's test command (npm test / pnpm test / pytest — discover and run it) showing 0 failures and at least one new test referencing "FirstResponseTime" or "tag filter"
  2. `git diff --stat` showing changes confined to the dashboard feature dir, the routes/queries layer, and one test file — NO changes to auth, billing, webhook, or migration files
  3. A printed checklist with each item marked ✓: [card renders] [filter affects all cards] [empty-state handled] [loading-state handled] [new test added] [lint clean]
  4. The exact command you used to start the dev server and the URL it served, plus a `curl -s -o /dev/null -w "%{http_code}"` against that URL showing 200

Constraints that must hold:
  - Do not modify: any file under auth/, billing/, webhooks/, migrations/, or .env*
  - Do not add new top-level dependencies without printing the package name and a one-line justification first
  - Do not change the Gorgias API client signature; consume it as-is
  - All commits must be on the current worktree branch — do not switch branches

Stop after 20 turns OR 45 minutes OR when the evaluator reports "no progress" for 3 consecutive turns, whichever comes first.
```
**───────────────────────────────────────────────**

**Pre-flight checklist:**
- [ ] `git status` clean, on a fresh worktree branch off `main`
- [ ] Gorgias API key + dashboard env vars present in `.env.local`
- [ ] Baseline test command identified and passing (run it once, note the command)
- [ ] Last successful deploy SHA noted (rollback anchor)
- [ ] Checkpoint commit `chore: pre-goal baseline` pushed

**Auto-mode posture:** Full-auto. Manual approval gate ONLY on `git push` and any `npm install`/`pnpm add`.

**Evidence I'll see if it's working (base case):**
- By turn 5: file list of the existing dashboard, identification of the chart/card component pattern, the test command echoed
- By turn 10: new card scaffolded, query written, dev server printed
- By turn 15: filter wired, tests green, diff-stat printed

**Upside scenario:** Claude notices an existing `useTagFilter` hook or similar and reuses it, cutting runtime in half and producing a cleaner diff than I would have written by hand.

**Kill criteria (`/goal clear` immediately if):**
- Diff touches anything in the constraint list
- Adds a new charting library (existing one must be reused)
- 3 consecutive turns where evaluator reason mentions "no progress" or "still investigating"
- Any modification under `migrations/` or to a Supabase/DB schema file

**Confidence:** **M** — Weakest assumption: that MM Hub has a runnable test suite and a dev-server entry point that Claude can self-discover. If it doesn't, drop to L and run a 5-turn discovery `/goal` first that just maps the project.

---

### ─────────────────────────────────────────────
### GOAL 2 · PIP License Manager — Add "renewal-discount sensitivity" simulator scenario + CRUD UI for scenario presets
### ─────────────────────────────────────────────

```
Repo / worktree:   ../pip-license-mgr.wt-renewal-sim   (worktree off main)
Blast radius:      Low — internal tool, no external API surface, no customer-visible billing change
Expected runtime:  ~15–20 turns ≈ 35–50 min
Asymmetric bet:    Medium. Upside = the simulator becomes the source-of-truth for renewal pricing conversations next quarter. Downside = a CRUD layer you'd have written in 90 min anyway.
```

**Why this over alternatives:**
Different client surface from GOAL 1 (true parallelism), and the cost simulator directly informs pricing decisions you're making this quarter — so the artifact has both code value and decision value. 2nd-order: scenario presets become reusable inputs for the P&L dashboard later.

**────── /goal directive (paste verbatim) ──────**

```
/goal Extend the License Manager cost simulator with a "renewal-discount sensitivity" scenario: given a base license cost and a discount curve (5% / 10% / 15% / 20%), compute projected revenue retention over a 12-month horizon for an input cohort size. Add CRUD endpoints (list/create/get/update/delete) for saving and naming scenario presets. Persist to the existing datastore — do not introduce a new one.

Prove completion by surfacing the following in the transcript:
  1. Output of the project's test command showing 0 failures, with at least 4 new tests covering: scenario calculation correctness for a known fixture, CRUD list returns, CRUD create+get round-trip, CRUD delete removes the row
  2. The actual numeric output of running the simulator from the CLI/REPL (or a one-off script) against a 1000-cohort 10%-discount fixture — print the projected retention curve as a 12-row table
  3. `git diff --stat` showing changes confined to the simulator module, the routes/api layer, the persistence adapter, and tests — NO changes to authentication, user model, or billing-execution code
  4. Output of `curl` against the new list endpoint after seeding one preset, showing the JSON response

Constraints that must hold:
  - Do not introduce a new database, ORM, or persistence library — use what the project already uses
  - Do not modify the existing license-issuance code path
  - Do not modify auth middleware or RBAC rules
  - All new endpoints must reuse existing auth middleware unchanged
  - Persisted preset records must include created_at / updated_at if the existing pattern uses them

Stop after 22 turns OR 60 minutes OR when no test has been added or modified in the last 5 turns, whichever comes first.
```
**───────────────────────────────────────────────**

**Pre-flight checklist:**
- [ ] `git status` clean, on a fresh worktree branch off `main`
- [ ] DB connection / seed script verified working (`run` and confirm)
- [ ] Existing simulator tests pass on a clean checkout — note the command
- [ ] Auth middleware path identified (so the constraint check is concrete)
- [ ] Checkpoint commit pushed

**Auto-mode posture:** Full-auto. Manual approval gate on `git push`, on any DB migration command, and on any `npm install`/equivalent.

**Evidence I'll see if it's working (base case):**
- By turn 5: simulator file located, persistence pattern identified, test command echoed
- By turn 10: scenario calculation written + first test green
- By turn 15: CRUD endpoints scaffolded, list+get tests green
- By turn 20: full diff-stat printed, retention table printed

**Upside scenario:** Claude finds an existing scenario base class or strategy pattern and the new scenario plugs in with ~30 lines, freeing turns to add the second-order win — wiring presets to a quick UI dropdown.

**Kill criteria (`/goal clear` immediately if):**
- Any change under `migrations/` that isn't a single additive table for presets
- Adds a new ORM, query builder, or DB driver
- Touches license-issuance or billing-execution code
- 5 turns elapse with no test added or modified
- Test count goes *down*

**Confidence:** **M** — Weakest assumption: PIP License Manager has a clean simulator boundary I can extend without refactoring. If the simulator is entangled with the billing-execution path, drop to L and split into two `/goal`s (extract first, extend second).

---

### ─────────────────────────────────────────────
### GOAL 3 · MdM8 — Offline SMS prompt evaluation harness (zero Twilio sends) — **ASYMMETRIC BET**
### ─────────────────────────────────────────────

```
Repo / worktree:   ../mdm8.wt-evals-harness   (worktree off main)
Blast radius:      Low-Medium — touches MdM8 repo but operates strictly offline; no Twilio creds present in this worktree
Expected runtime:  ~18–25 turns ≈ 40–60 min
Asymmetric bet:    HIGH SKEW. Upside = every future MdM8 prompt change is now de-risked with a regression suite. You ship faster AND safer on the highest-blast-radius project in the portfolio. Downside = a few hours of harness code that lives in a side dir even if abandoned. Asymmetry: ~50× upside over downside.
```

**Why this over alternatives — this is the asymmetric bet:**
MdM8 is your highest-blast surface (customer-facing SMS, A2P-registered, real revenue path). Today every prompt change is an intuition call. A canned-conversation eval harness converts that into a verifiable property: the prompt must pass N regression cases before merge. Compounds on every future change. 3rd-order: the same harness becomes the foundation for prompt-A/B testing once you have traffic data.

**────── /goal directive (paste verbatim) ──────**

```
/goal Build an OFFLINE evaluation harness for the MdM8 SMS prompt. The harness loads the production system prompt from its existing location, runs 8 fixture conversations through the Claude API directly (NOT through the Twilio webhook path), and asserts properties on each turn's output. Properties: (a) response is ≤ 320 chars, (b) no profanity from a basic blocklist, (c) escalation-trigger phrases produce the documented escalation handoff token, (d) refusal cases (out-of-scope medical advice) produce a refusal containing a documented disclaimer phrase. Output is a pass/fail report per fixture with diffs on failures. Wire it as a new test target — do not couple it to the existing app boot path.

Prove completion by surfacing the following in the transcript:
  1. Full path to the production system prompt file you are loading (verify it exists with `ls -la <path>` printed)
  2. Output of running the harness end-to-end, showing all 8 fixtures with PASS/FAIL per assertion and a final summary line "X/8 passed, Y/8 failed"
  3. `git diff --stat` showing changes confined to a new top-level dir (e.g. `evals/` or `tests/evals/`) plus minimal wiring to the test runner — NO changes to webhook handlers, Twilio client code, Supabase migrations, auth, or the production prompt itself
  4. Confirmation printed by the harness at startup that no Twilio environment variables are loaded (e.g. `assert TWILIO_ACCOUNT_SID is None — confirmed offline`)
  5. The fixture file list (`ls evals/fixtures/` or equivalent) showing the 8 fixture files

Constraints that must hold:
  - DO NOT modify the production system prompt file in any way — read-only
  - DO NOT modify webhook handlers, Twilio client wrappers, or Supabase code
  - DO NOT add Twilio creds, send any SMS, or call any Twilio API
  - DO NOT call ElevenLabs (TTS) APIs
  - The harness must call the Claude API directly with the loaded prompt; ANTHROPIC_API_KEY must be the only external credential it requires
  - All fixture conversations must be invented or anonymized — do not use real patient data even if it appears in repo history
  - Run within the worktree only; no force pushes, no branch switches

Stop after 25 turns OR 75 minutes OR if the harness has been "almost working" for 4 consecutive turns without a successful run, whichever comes first.
```
**───────────────────────────────────────────────**

**Pre-flight checklist (most rigorous of the three — earned by blast tier):**
- [ ] Worktree created from `main`, `git status` clean
- [ ] `env | grep -iE 'twilio|elevenlabs'` returns NOTHING in this worktree's shell
- [ ] `ANTHROPIC_API_KEY` set and validated with a 1-token test call
- [ ] Production system prompt file path confirmed by hand (`ls -la <path>`)
- [ ] Repo history `git log --all --oneline | grep -i 'patient\|phi\|hipaa'` reviewed for any sensitive content that fixtures must avoid
- [ ] Checkpoint commit pushed; remote tracking branch set

**Auto-mode posture:** Manual approvals on: `git push`, any file write outside `evals/` or `tests/evals/`, any package install, any network call besides Anthropic API. Full-auto on Anthropic API calls and within-evals-dir file ops.

**Evidence I'll see if it's working (base case):**
- By turn 5: prompt path located + printed, fixture file scaffolded, harness skeleton present
- By turn 10: 1–2 fixtures running end-to-end, even if asserting trivially
- By turn 15: all 4 assertion types implemented against ≥1 fixture
- By turn 20: 8 fixtures present, harness produces a pass/fail report

**Upside scenario:** Claude proposes a `--update-snapshot` mode for refusal-text drift, turning the harness into a snapshot-testing tool you didn't ask for but absolutely want.

**Kill criteria (`/goal clear` immediately if):**
- Any diff touches webhook handlers, Twilio client, ElevenLabs client, Supabase migrations, or the production prompt file
- The harness attempts to load Twilio env vars or import a Twilio SDK
- A fixture contains anything resembling real patient data
- 4 consecutive turns of "almost working" without a green harness run
- Any new top-level dependency on a Twilio, ElevenLabs, or messaging library

**Confidence:** **H on durability and asymmetry, M on cycle-time** — Weakest assumption: that the production system prompt lives in a single discoverable file (vs. assembled at runtime from multiple fragments). If it's assembled, the harness needs an "assemble then snapshot" step, which adds ~5 turns. Pre-flight resolves this in 30 seconds.

---

## Phase 3 — Launch Sequence

**Parallelism map:**
- **GOAL 1 (MM Hub)** — full-auto, dedicated worktree, parallel-safe
- **GOAL 2 (PIP License Manager)** — full-auto, dedicated worktree, parallel-safe
- **GOAL 3 (MdM8 evals)** — supervised approvals on (push / non-evals writes / installs / non-Anthropic network), separate worktree

GOAL 1 and GOAL 2 can run **in parallel** (different repos, both full-auto, both low blast). GOAL 3 should run on a **third parallel worktree** but with you glancing at it every ~10 minutes for the approval prompts. The MdM8 surface earns the eyes-on time even though the harness itself is offline.

**Serial fallback order (if you only run one at a time):**
1. **GOAL 3 first** (asymmetric bet — earliest you start it, the more future MdM8 changes it de-risks)
2. **GOAL 1 second** (faster turnaround → quick win + invoice line)
3. **GOAL 2 third** (longest, most contained — fine to run overnight)

Rationale for that order: GOAL 3's value compounds with time-since-built. GOAL 1 produces revenue. GOAL 2 is the lowest-urgency-highest-quality candidate — perfect for unattended runs.

**If you only run one, run this:** **GOAL 3.** It's the only one whose value compounds on every future change to your highest-blast project.

**Wall-clock vs human-attention:**
- Total wall-clock if all three parallel: **~60–75 min** (gated by GOAL 3)
- Total human-attention-minutes: **~15–20 min** (5 min pre-flight × 3, plus ~5 min of approval-clicking on GOAL 3)
- **Ratio ≈ 4×** leverage on attention. The whole point.

**Loop-vs-goal swap consideration (per brief):**
None of the three should be a `/loop` — all are condition-based one-shot artifacts. **However**, GOAL 3's *output* (the harness) is the natural input to a future `/loop 1d run-mdm8-evals` that you should set up the day after GOAL 3 ships. That's the second-order win I'd queue immediately after.

---

## Verification (How to confirm the plan was executed correctly)

After each `/goal` returns:
1. `cd` into the corresponding worktree, run `git log --oneline main..HEAD` — confirm commits exist and look sane
2. Run the test command from the directive's evidence item #1 yourself — confirm Claude wasn't lying about green
3. Run `git diff --stat main..HEAD` — confirm the diff stays inside the constraint zone
4. For GOAL 3 specifically: run the harness yourself once, confirm the report matches what was in the transcript, and grep the diff for `twilio` / `elevenlabs` / `migrations/` — must return zero hits

Plan-level success = three worktrees, three green test runs, three diffs that respect their constraint zones, and one `/loop` to schedule for tomorrow.
