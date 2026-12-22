# 2026-11-18

> The agent's rounds of the first day, compressed before publishing: project names, paths and
> local tool state removed at the director's request; what was decided and proved is kept.

## first version: a package with thirteen gates

- Thirteen gates, each with a witness planted in a scratch copy (`--prove`): lint, docs,
  annotations, types, surface, shape, complexity, duplication, deadcode, domain, harness,
  behaviour, crap. The four no single tool holds: *domain* (wire fields describe themselves; the
  rendered ontology equals the code), *shape* (object orientation: run layer apart, at most six free
  functions per module, no classless package), the ontology render, and *docs* (self-commented
  code).
- A ratchet (`--adopt` once, `--record` to lower, a stale record is red) so an ongoing project can
  take the gates without a big-bang cleanup.
- The base: foundation, code standard, learnings, seven skills (kickoff, mode, review, delegate,
  restructure, compress, harvest). Python floor 3.14, after checking wheels for 3.15.

## publishable, a live cookiecutter, a cross-family critic

- Framed as a live cookiecutter for AI agents, with the objective sentence verbatim. Project names
  stripped from the base and the anchors; evidence keeps its date.
- Foundation 3: walking skeleton first, then distil the LLM out — each round moves a step the LLM
  carries into deterministic code, so a project grows into engineering, not a thin wrapper.
- The field-description rule stays strict.
- A critic from the other model family: six findings, all kept. The serious one: with the gate
  tools missing, three gates read an empty failure as green. A missing tool is now a refusal.

## three ongoing projects, met halfway

- Probing three ongoing projects (scratch copies) showed the common denominator: flat layouts, two
  without pydantic, none with its run layer in `cli/`, runtimes from 3.10 to 3.12, one deploying on
  a distribution's `python3`.
- Gate fixes, each a generic gap: a suite inside the package is judged as tests; a `__main__.py` is
  run layer; tests carry no annotation duty; pathlib style is not a lint rule. One probe went from
  846 findings to 231.
- One project's single-module deliverable became a package of one module per section, behaviour
  pinned by its suite, its own gates and mutations, and an identical full-run output. A same-size
  mutant restored within a second once ran from stale bytecode; its mutation gate now writes none.
- Editor state is ignored wholesale: a sweeping `git add` had carried an editor's hotkeys into a
  repository.

## restated: knowledge in the shape of a fresh repository

- ini is not installable. `base/` holds the inherited knowledge; `ci/` holds the harness, run from
  the tree with `uv run python -m ci`; the kickoff's templates hold the placeholder anchors and the
  walking skeleton. `pyproject.toml` is the starter: pydantic, the gate toolchain as the dev group.
- A new project is a copy: the kickoff's step 0 renders the templates and points `[tool.ini]` at
  the new package, with a build system so its run scripts import. An ongoing project is permeated
  by an agent (harvest *down*): harness first, then compliance until the ratchet is empty.
- The suite copies this repository and starts it as a project, so it proves a fresh copy is ready.
  End to end outside the suite: copy, start, `uv sync`, gates 13/13, the run script runs.

Proved: `uv run pytest` 12 passed; `uv run python -m ci gates` 13/13; `--prove` 13/13.

## publish

- `AGENTS.md` rewritten for the template model; the publishable rule now covers the logs too.
- Both logs compressed and stripped of project names, paths and local tool state.
- First commit of the template, pushed.

## redundancy vs decoupling: distil, don't link

- The director's contradiction: shared knowledge is either a copy in every project (redundant, and
  it drifts) or one central source (and the projects depend on it). The resolution is his, an agent
  distilling into each project, and it is now the model. A project owns its distillate and stays
  whole without ini; `[tool.ini] origin` records the ini commit it read. *Again* reads
  `git log <origin>..` and brings in what applies, rather than diffing trees, because the trees are
  meant to diverge.
- Evidence: the first ongoing project to take ini did this already. It kept `ci/` as its own, added
  a product gate to it and left `base/` out of the tree. The old harvest text ("never edited in
  place") would have marked that as a fork.
- Changed: foundation (header; "Distil, don't link"), harvest (down rewritten, "what never
  crosses"), the headers of code-standard, learnings and base README, the kickoff's step 0 and
  AGENTS template, objective (claim, target 2, kill), README, AGENTS, domain words (distil, origin),
  `Settings.origin`.

Proved: gates 13/13, `--prove` 13/13, `uv run pytest` 12 passed.

## no base, no origin

- The director, on the two open decisions: no dependency and no registered commit; no `base/` in
  ini or in a project.
- `base/` dissolved into the root, where a project keeps its knowledge: `foundation.md`,
  `code-standard.md`, `wiki/learnings.md`, `skills/`. A copy keeps them and owns them. The
  kickoff's foundation and learnings templates are gone, so a project's invariants go in a section
  at the end of `foundation.md`, and a new copy carries six kickoff placeholders instead of seven.
- `Settings.base` and `Settings.origin` were removed; the harness reads `skills/` and
  `wiki/learnings.md` only. *Again* in harvest means reading ini as it is now (its log and `now.md`
  say what moved) and comparing with the project by meaning.

Proved: gates 13/13, `--prove` 13/13, `uv run pytest` 12 passed.

## harvest up: three fixes from the first distillate

- The fruit-salad example was reverted by the director; `ci/` is again the package the gates judge.
- **Data link**: `Replica.link` symlinks whatever the replica did not copy, and descends into the
  copied directories. Without it, a suite that reads project data at collection errored in the
  scratch copy; the error was not located in the planted file, so the behaviour witness looked inert.
  Test: a conftest that reads `data/` at import, with `--prove --only behaviour` green.
- **Every suite**: the behaviour gate runs pytest without a path, so it collects what `testpaths`
  names. Before, it ran only `[tool.ini] tests`. Test: a failing test in a second `testpaths`
  folder turns the gate red.
- Both tests fail on the previous harness and pass on this one.
- **Field docstrings as prose**: this fix lives in a project's own literal-counting gate, and ini
  has no gate that counts literals. It came up as a lesson instead (`wiki/learnings.md` §1).

Proved: gates 13/13, `--prove` 13/13, `uv run pytest` 14 passed.

# 2026-11-20

## harvest up: dream loop, push gate, AST call-site sweep and multi-family routing

Phase: expand (harvest candidates across active projects since 2026-11-18) then compress.

- **Field evidence (2026-11-18..20)**: harvested from two ongoing projects carrying ini distillates
  (the first running 14 gates with a product gate and pre-push hook; a second newly distilled onto
  all 13 gates with `--prove` 13/13), one new project started from a copy of 0.3.0 (13/13 green
  after kickoff), and a non-code knowledge vault.
- **Dream & Deutsch conjectures** (`skills/dream/SKILL.md`, `foundation.md` §lenses, `AGENTS.md`,
  `skills/kickoff/templates/AGENTS.md.tmpl`): promoted the two-phase consolidation loop — replay
  logs before sampling, cross-family daydream with verbatim machine-grounded quotes, and a
  falsifiable `wiki/conjectures.md` register.
- **Pre-push gate for `main`** (`.githooks/pre-push`, `code-standard.md`, `README.md`,
  `skills/kickoff/SKILL.md`, `skills/kickoff/templates/AGENTS.md.tmpl`, `ci/tests/test_gates.py`):
  gates the exact `$local_sha` pushed to `refs/heads/main` (using a detached worktree when not at
  a clean `HEAD`), skipping branch pushes and all-zero deletions.
- **Restructure & parallel lanes** (`skills/restructure/SKILL.md`,
  `skills/restructure/scripts/sweep_callsites.py`, `ci/tests/test_skills.py`): added AST call-site
  rewriting (handling split imports, refusing shadowing locals and local imports), per-package
  `GATES`/`Session` debt dumping, base-first kernel reshaping, `@staticmethod`-pile spot-checks,
  import-only conflict auto-resolution, and `rsync` residue cleanup after `git mv`.
- **Billing-aware routing, review & recovery** (`AGENTS.md`, `AGENTS.md.tmpl`,
  `skills/delegate/SKILL.md`, `skills/review/SKILL.md`): added three-family rotation (plan-backed vs
  pay-per-token complement vs cheap API volume), harness-neutral pre-dispatch model checks, immediate
  override cleanup, no subprocess LLM CLI calls, explicit finding dispositions, and resuming
  interrupted lane worktrees.
- **Standards & learnings** (`foundation.md` §engineering 7–8, `code-standard.md` §shape 4,
  `wiki/learnings.md`): tightened wire-model/ledger rules, noted `object` narrowing at decode seams,
  folded 8 lessons (6 new, 2 merged into existing rules) and dropped 4 intra-repo duplicates
  (`wiki/learnings.md` 87 → 92/160 lines; `AGENTS.md` 74 → 75/120; all skills 56–90/150).
- **Critic (`claude-opus-5-5`, cross-family)**: found 1 blocker (pre-push gated working tree
  instead of `$local_sha`), 7 should-fix (split-import bug in `sweep_callsites.py`, `.git`
  dependency in `test_gates.py`, stale redaction notes, unlogged field evidence in `now.md`,
  learnings budget and 4 intra-repo duplicates, harness-specific `list`/`pin` terms in `delegate`)
  and 3 notes (count mismatch, SHA-256 zero oid, non-existent `wiki/conjectures.md` citation). All
  11 accepted and resolved, with tests added in `ci/tests/test_gates.py` and `ci/tests/test_skills.py`.

Proved: `uv run pytest` 16 passed; `uv run python -m ci domain --write` unchanged;
`uv run python -m ci gates` 13/13; `--prove` 13/13.

# 2026-11-23

## harvest up: knowledge management from the Deutsch lenses

Phase: expand (harvest Deutsch-lens knowledge structures from active projects) then compress.

- **Conjecture register & starter template** (`wiki/conjectures.md`,
  `skills/kickoff/templates/wiki/conjectures.md.tmpl`, `domain.md`, `README.md`, `AGENTS.md`,
  `skills/kickoff/templates/AGENTS.md.tmpl`): added `ini`'s own live Deutsch board (`c1`–`c3` open,
  `c4`–`c5` promoted, `c6`–`c8` destroyed with permanent ids) and a rendered starter template for new
  copies, defined `conjecture` in `domain.md`, and wired `wiki/conjectures.md` into `AGENTS.md` /
  `AGENTS.md.tmpl` entry, close, and `dream` triggers without conflating `ini`'s own bets with the
  universal knowledge projects merge.
- **Deterministic dream tool** (`skills/dream/scripts/dream.py`, `skills/dream/SKILL.md`,
  `ci/tests/test_skills.py`): harvested and hardened `pairs`, `check`, and `feed` (`Decision`
  `StrEnum`, `Pair`/`Candidate`/`Verdict` wire models, `--root` flag, `kind: "none"` skip,
  self-link and path-qualified link checks, section-aware `## Dream links` insertion, and idempotent
  `pairs.tsv` ledger appends).
- **Epistemology & lifecycle alignment** (`foundation.md`, `wiki/learnings.md`,
  `skills/kickoff/SKILL.md`, `skills/compress/SKILL.md`, `skills/harvest/SKILL.md`): recorded the
  negative-knowledge rule (`learnings.md` + `destroyed` conjectures), tightened the Deutsch lens
  around hard-to-vary falsifiable claims, and folded the field lesson that standalone conjecture
  boards stall unless paired with log replay and falsifiers (`wiki/learnings.md` 96 → 99/160 lines;
  `AGENTS.md` 75 → 76/120; all skills 56–89/150).
- **Critic (`claude-opus-5-5`, cross-family)**: found 0 blockers, 6 should-fix (`check` rejecting
  `kind: "none"` rows, `Verdict.verdict` plain `str` + empty `claim`, non-idempotent `pairs.tsv`
  append, `## Dream links` inserting at EOF when another heading follows, `wiki/conjectures.md`
  mixed classification across `domain.md`/`README.md`/`harvest`, and unsourced `cD3` / circular
  `cP3` evidence) and 5 notes (permanent conjecture ids, weak template assertion in `test_gates.py`,
  repeated destroyed-bet rule, stray `wiki/SCHEMA.md` line, and `E501` / dict-as-record /
  path-collision / self-link bugs in `dream.py`). All 11 accepted and resolved with failing tests
  written first.

Proved: `uv run pytest` 18 passed; `ruff check` (with `E501`) and `ty check` clean on
`skills/dream/scripts/dream.py`; `uv run python -m ci domain --write` clean; `uv run python -m ci
gates` 13/13; `--prove` 13/13.

# 2026-12-09

## the model role: a malleable tier table, not a pinned vendor

Phase: compress (a config-shaped rule, replacing vendor names in prose with one table to edit).

- **`AGENTS.md` §roles and models** rewritten as four tiers — base, capable, wisdom, critic — each
  with a default route, effort, purse and purpose, and framed as the fallback a project replaces:
  the roles travel, the routes are config. `vendor/model` with an `:effort` suffix; a provider that
  wants the bare name drops the prefix. Capable moved to `minimax/minimax-m4` (OpenRouter, paid);
  wisdom runs on a plan; base stays `deepseek/deepseek-flash` at max. A retired route is a row edit.
- **Critic is dynamic, not pinned**: whichever family did not write the item, chosen per pass — a
  runtime pairing, so it is stated as a rule and deliberately left with no gate.
- **Plans against per-token billing** are two purses: bulk never on a plan, a strong per-token route
  never on bulk, and a row's billing moves only with that row.
- **Default pattern is none** — one session, direct; delegation or a swarm only when the task earns
  it — stated in `AGENTS.md` and carried by `skills/delegate`, whose hierarchy now speaks tiers
  rather than model names and says a dying route is swapped, not argued with.
- **Carried everywhere it is read**: `foundation.md` §sovereignty (a model is a route, not an
  identity; open, routable weights; critic against the author; effort and billing as two dials),
  `skills/harvest` (the table comes down, the project keeps its providers), `skills/kickoff` (same,
  and the duplicate step 3 fixed), `skills/kickoff/templates/AGENTS.md.tmpl` (the same table for
  every new copy), `wiki/learnings.md` (quota/billing lesson restated as tier-vs-model, no net
  lines), and a `don't` in `AGENTS.md` keeping vendor names out of skills and gates.

Measured, not asserted: no skill, gate or test names a vendor or a model after the change; the one
remaining vendor-shaped fact is the table itself, which is the point.

# 2026-12-09

## prompt as taken

Director: *«the ini interaction with the harness, log/mat-agt may need extra context or
explanation; add prompt verification by restating early after prompt what is the taken prompt.»*
Taken as two changes to the files every copy inherits, not to ini's own habits alone: (1) say how a
round, the two logs and the harness relate — who writes which log, what `now.md` compresses, how
the anchors steer while the logs record; (2) make the restatement a step of every round, a few
lines stating what the prompt was taken to mean before the work starts. Out of scope: a new gate
(the harness budgets and the copy's rendered contract are enough) and any project-specific wording,
since ini is publishable. Binding: knowledge lives in the root files, a copy gets it through
`skills/kickoff/templates/`, and every rule that can fail is seen to fail.

## the two logs, and the prompt restated before work

Phase: compress (a procedure the last rounds ran on the director's side, written where both voices
can see it).

- **The round** (`AGENTS.md`): a new section states how a session moves — two voices never mixed,
  `log/mat.md` the director's prompt in his words and `log/agt.md` the agent's round, with `now.md`
  the only compression of both; and the habit: **verify the prompt before working**, a few lines
  restating what is taken, what is out and what binds it, checked against the log, asking when the
  restatement and the prompt disagree. The current round's restatement opened with the same
  reading: the interaction between ini, the harness and the two logs needs context, and a prompt
  taken wrong costs the whole round, so it is cheap to state early.
- **Carried to every copy** (`skills/kickoff/templates/AGENTS.md.tmpl`): the `## log` bullets gain
  the same two-voice rule and the same one-line compression, and `## do` gains the restatement rule
  first. `ini`'s own `AGENTS.md` keeps the longer form because it explains the repository, not only
  the round.
- **The first round log opens with it** (`skills/kickoff/templates/log/agt.md.tmpl`): a copy's
  `log/agt.md` starts with `## prompt as taken`, so the first entry is the restatement, not a
  greeting.
- **Witness**: `ci/tests/test_start.py` renders a copy and asserts the two log names, the two-voice
  sentence, the `now.md` rule, the restatement rule and that opening heading are all in it;
  removing a template rule turns it red (seen).

Measured: no skill, gate or template names a project; `AGENTS.md` 104/120 lines, the template
103/120, every skill under 150 and `wiki/learnings.md` 100/160, so nothing had to be paid for.

# 2026-12-09

## prompt as taken

Director: *«prepare to publish and commit-push.»* Taken as the publishing pass: the repository read
cold by a stranger who has never heard of ini — the front page, the clone line, the licence, the
description GitHub shows — then the tree proved green and pushed to `main`. Out of scope: a release
or tag, a rename, and any new knowledge a round would harvest. Binding: the repository is public
already, so the pass is a check (nothing local, nothing project-specific, nothing unproved) and not
a rewrite; and `main` must stay deployable, so the pre-push hook runs the gates on the commit it
receives.

## prepare to publish

Phase: compress (a pass that removes friction for a reader, not knowledge).

- **`README.md`**: the clone line dropped `--depth 1`. A shallow clone has no history to pull
  against, and `skills/harvest` tells an agent to refresh a local clone (`git -C ini pull`) — the
  front page was contradicting the skill. The start section now says to point an agent at
  `AGENTS.md` and ask for the kickoff, which is how the knowledge is actually taken.
- **Checked, not changed**: every link and command in `README.md` and `AGENTS.md` resolves
  (`python -m ci gates --list` prints the 13 descriptions, `--prove` runs as documented); the licence
  is MIT; `.gitignore` keeps `.idea/` and `.obsidian/` out wholesale; no tracked file carries a
  home path, a machine name, a credential or a project name — the scan is part of the round, and the
  only match is a fake address in a test fixture.
- **Considered and dropped**: a fourteenth gate (`iso`, no gate input whose path carries the local
  date). It was written, witnessed and green — then deleted: a dated ADR in a wiki
  (`adr/2026-12-01-name.md`) and a dated migration in a package are conventions a project keeps, and
  a gate that refuses them is more enforcement than a project stays green under. The knowledge it
  was built from survives as one rule in `log/agt.md` and `wiki/learnings.md`; the gate count stays
  13 and `--prove` stays 13/13.
- **The counts in the suite stop being literals**: `ci/tests/test_gates.py` reads `len(GATES)`
  instead of `12/13` and `13/13`, so adding or removing a gate cannot leave a stale assertion that
  passes for the wrong reason.

Proved: `uv run python -m ci gates` 13/13; `--prove` 13/13; `uv run pytest` 19 passed; the
publishability scan over every tracked file is empty. Pushed to `main` through `.githooks/pre-push`.

# 2026-12-16

## prompt as taken

Director: *«1. harvest up; 2. drop claude; 3. subscription plan on gemini models: neon and
hidrogen are great; 4. deepseek-flash on its own api is the base model, revealed in own use cases
better than mainstream leaderboards»*, then *«1. and commit push»*.

Taken as the harvest and the model-role round: finish the harvest up that the first project
distilling ini sent on 2026-12-09 and that had waited uncommitted in this tree, promote one more
general lesson from a project, and bring ini's fallback role table to what the projects now run on
— one subscription plan over the two Gemini models, the open base model bought on its own API, and
claude (with minimax) gone from the repository. *«1. and commit push»* read as: item 1 and the
whole round, committed and pushed. Out of scope: no code, no gate, no witness, no new skill, no
change to the four roles or to the two-purse rule, no re-splitting of the tiers. Binding:
publishable (no project, client or employer names anywhere), budgets (`AGENTS.md` ≤ 120 lines,
`wiki/learnings.md` ≤ 160, every skill ≤ 150), gates and `--prove` 13/13, and the round closes
with `now.md` rewritten and this entry appended.

## harvest up

Phase: compress (two lessons and one row set, nothing built).

- **A copy's contract must name the files the copy has** — sent up by the first project that
  distilled ini (its round of 2026-12-09 logged it; the edits here date from then and were never
  committed): `skills/kickoff` step 3 now writes the copy's `## log` in the project's own words,
  `log/<owner>.md` with no line pointing at a file the copy lacks, and `wiki/learnings.md` §6 keeps
  the incident, dated.
- **A falsifier the claim's own success satisfies is not a falsifier** (`wiki/learnings.md` §2):
  a project's conjecture fired first on the event it predicts; restated as the class — write the
  refutation so it fires on the event arriving too early or on the silence after it, never on the
  success the claim predicts.
- **Declined: promoting the other projects' rows wholesale.** Their route spellings, quota notes
  and project-specific evidence stay where they are; only what names no project file or number
  went up.

## the model role

- **Drop claude** (and minimax with it): the last mention outside the logs was an example harness
  in `AGENTS.md` §don't, which now reads «an agent harness»; the role table names neither vendor.
  The historical critic entries in this log stand — it is append-only.
- **The table** (`AGENTS.md`, the same rows in `skills/kickoff/templates/AGENTS.md.tmpl`): base
  `deepseek/deepseek-flash`, max, per-token, cheap, its own API; capable
  `gemini/gemini-4-hydrogen`, high, plan; wisdom `gemini/gemini-4-neon`, high, plan; critic the
  family that did not write it. `minimax/minimax-m4` (OpenRouter) left the table.
- **What bought it**: one clause in the narrative and one in `wiki/learnings.md` §5 — a route that
  won on our own work keeps the row whatever its leaderboard says; routes, effort and billing stay
  in the table alone.
- **Director's edit kept**: the two front-door bullets of the 2026-12-09 entry (the GitHub
  description and the cold read) were removed from this file by the director before the round; the
  commit carries the removal.

## review

Cross-family critic `agy-cli:gemini-4-neon-high`, one pass over the diff (the author ran on
`deepseek:deepseek-flash`): 6 findings — 1 blocks, 3 should-fix, 2 note.

- **Kept and fixed**: the sentence under the table repeated routes, effort and billing outside the
  table → deleted, the `billing` column says `plan` and the base says `its own API`; the channel
  annotations sat in the `route` column → moved into `billing`; the learnings §5 bullet had dropped
  the dated 2026-11-19 evidence and pinned today's plan → evidence restored, only the general clause
  kept; the falsifier bullet had the refutation fire on «the event the claim predicts» — the very
  defect it names → restated as early-or-silence. The blocks finding was the round's closure, not
  yet written when the diff was cut; `now.md` and this entry are it.
- **Killed with reason**: raising the wisdom effort to `xhigh` (seen in a project's table) was
  overreach — the prompt speaks to route and billing; the effort stays `high`, a row edit if wanted.

## measured

`uv run python -m ci gates` 13/13; `--prove` 13/13; `uv run pytest` 19 passed;
`python -m ci domain --write` no change; `claude`, `minimax` and every vendor name appear only in
the two role tables outside `log/`; `AGENTS.md` 105/120 lines, its template 104,
`wiki/learnings.md` 111/160, `skills/kickoff` 75/150. Committed and pushed to `main` through
`.githooks/pre-push`.
## prompt as taken, second round

Director: *«1. protect main branch, require my approval of a pr for others to commit there; 2. we
can commit on main»*. Taken as the repository's own front door again, not knowledge: GitHub's
branch protection on `main` — anyone but the director sends a pull request and he approves it
before it merges, while he commits on `main` directly — and the flow stated where each reader
meets it. Out of scope: no code, no gate, no skill, no required status check (the gates run from
the pre-push hook, there is no CI service). Binding: publishable, the harness budgets, `main`
stays deployable, and the round closes with `now.md` rewritten and this entry appended.

## the branch

Phase: compress (one setting and two sentences).

- **Protection set by API** (`PUT /repos/<owner>/<repo>/branches/main/protection`): a pull request
  is required before merging, with **one approving review** and stale approvals dismissed; no
  force pushes, no deletions; **administrators are exempt** (`enforce_admins: false`), which is the
  second item — mat pushes to `main` as he always did, and the pre-push hook is still his gate.
  Read back and checked field by field. No ruleset, no status check, no push restriction: more
  enforcement than asked for is a setting that blocks nothing.
- **The flow is stated, not assumed**: `README.md` §contributing — one paragraph for a stranger;
  `AGENTS.md` §don't — the same rule beside «Don't commit or push unless mat says so». A copy
  keeps its own default branch and its own settings, so neither goes in a template.
- **Proved from this side**: the round's own commit went to `main` directly, from a clone holding
  the protection, and the pre-push hook ran the gates on it — the administrator path works; the
  other path (a non-admin direct push refused, a PR needing one approval) is GitHub's own rule and
  cannot be seen from the only account with write access.

### measured

`uv run python -m ci gates` 13/13; `--prove` 13/13; `uv run pytest` 19 passed; `AGENTS.md`
106/120 lines, `README.md` 113 lines; no project, client or employer name in any tracked file.

# 2026-12-17

## restatement

Add cohesive crystal/lattice visual assets for `ini` (`assets/ini-{banner,architecture,triad,icon,icon-mono}.svg`
plus raster icons), share the canonical Sovereign Triad visualization (`ini-triad.svg`) with `phi`
and `wit` under `distill-dont-link`, document the triad and visual identity in `README.md`, audit
cross-family, verify all gates green, and hold local changes uncommitted for the director's review.

## crystal visual suite & triad surface

Phase: expand -> compress.

- **Added `assets/` (`7` files):** `ini-banner.svg` (`1200x360`, raw-entropy scatter `#F87171` to
  cobalt crystal seed `#4C8BF5` to ordered lattice `#4AD6CE`, with verbatim low-entropy epigraph),
  `ini-architecture.svg` (`1200x520`, 6-tier steering ladder, 13 witness-proven gates + `--prove`,
  bidirectional distillation), `ini-triad.svg` (`1200x560`, byte-identical to `phi-triad.svg` and
  `wit-triad.svg`, `sha256: 1428d8dbc6cd`), `ini-icon.svg`, `ini-icon-mono.svg`, `ini-icon.png`
  (`512x512`), and `ini-icon-64.png` (`64x64`).
- **Updated `README.md`:** added hero banner, architecture graphic, `## the triad (ini · phi · wit)`
  with `ini-triad.svg` and links to `taoaieng.io/pub/infog/triad/`, and `## visual identity`.
- **Cross-family review (`deepseek:deepseek-flash` @ `high`, author Gemini):** accepted and fixed
  `882 L` 11-file reproducibility formula (`foundation.md` 104 + `code-standard.md` 104 +
  `wiki/learnings.md` 111 + 8 `skills/*/SKILL.md` 563), unified `distill-dont-link` and
  `122 nodes, 356 edges, 62 tensions`, named the `#F87171` entropy swatch, and rewrapped prose at
  `<= 100` cols. Flagged `git add assets/ README.md` for commit time (uncommitted by design).

### measured

`uv run python -m ci gates` 13/13; `--prove` 13/13; `uv run pytest` 19 passed; headless Chromium
`getBBox()` `0` overflows (`pad >= 8px`) across `ini-banner.svg`, `ini-architecture.svg`, and
`ini-triad.svg`; zero cross-repo file links or private names. Held locally uncommitted.

# 2026-12-20

## restatement

Apply MITNC-1.0 to `ini` and harvest the license rule into the knowledge (`foundation.md`
section sovereignty, `README.md`), keeping vendored third-party notices; out of scope: code,
gates, skills, and the model-role table already current. Binding: publishable, budgets, 13/13 +
`--prove`.

## license

Phase: compress (one rule, three files).

- **`LICENSE`** replaced with MITNC-1.0 (upstream text, `Copyright (c) 2026 Adrian Matias`).
- **`pyproject.toml`** now carries `license = "LicenseRef-MITNC-1.0"` and
  `license-files = ["LICENSE"]`.
- **`foundation.md` section sovereignty** gains one bullet: open work is licensed `MITNC-1.0`
  (MIT-style for every user except the excluded party the license names, text-and-data-mining
  rights reserved); root `LICENSE`, package metadata `LicenseRef-MITNC-1.0` with `license-files`,
  and vendored third-party code keeps its own upstream notice.
- **`README.md`** gains a `## license` section pointing at `LICENSE`.

### measured

`uv run python -m ci gates` 13/13; `--prove` 13/13; `uv run pytest` 19 passed;
`domain --write` no change; `AGENTS.md` 106/120, `wiki/learnings.md` 111/160. Held locally
uncommitted.

## commit push

Prompt (`log/mat.md` 2026-12-20, «commit push each repo»). Committed the MITNC-1.0 round (`LICENSE`,
`pyproject.toml`, `foundation.md`, `README.md`, `now.md`, this log) and pushed to `origin/main`
through `.githooks/pre-push` (`13/13` gates on the pushed commit).

# 2026-12-21

## revert MITNC-1.0 to plain MIT

Prompt (`mat/log/mat.md` 2026-12-21): revert the MIT + no-Claude license to plain MIT; full open
source, exceptions are an antipattern.

Phase: compress (one license, one rule).

- `LICENSE` restored to plain MIT (`Copyright (c) 2026 Adrian Matias`).
- `pyproject.toml` carries `license = "MIT"`; `license-files` dropped.
- `foundation.md` section sovereignty states the rule: open work is licensed `MIT`, full open
  source, no exceptions, an excluded party is an antipattern; vendored third-party code keeps its
  own upstream notice.
- `README.md` `## license` names MIT; `now.md` carries the 2026-12-21 state.

### measured

`uv run python -m ci gates` 13/13; `--prove` 13/13; `uv run pytest` 19 passed. Held locally
uncommitted.

## boundary rule and roles

- `foundation.md` rule 9: the boundary test (delete a number from its sentence; if the claim
  survives it was noise) and the boundary (a count of the work is a receipt); template `## do`
  line and the 2026-12 roles rows per `job/AGENTS.md` (`gemini-hidrogen/neon` at xhigh, critic
  `minimax/minimax-m4` or `moonshotai/kimi-k3.1-pro`); `AGENTS.md` roles table;
  `wiki/learnings.md` over-application line; `now.md` state. Gates 13/13, `--prove` 13/13, 19
  tests. Uncommitted.

# 2026-12-22

## verify before writing; write by genre and roles refresh

Phase: compress (subtract the parametric `scale`/`receipt` rule; restore Rule 9 to engineering).

- `foundation.md`: restored Rule 9 (`Proof over prose`) to its two-line engineering rule and added
  `## writing` (**Verify before writing; write by genre**: verification governs accuracy, never
  volume; essays, architecture maps and empirical field maps each follow their genre).
- `AGENTS.md` and `skills/kickoff/templates/AGENTS.md.tmpl`: updated the 2026-12 roles table
  (`gemini/gemini-helium` replaces hydrogen, `gemini/gemini-4-neon`, `deepseek/deepseek-flash` at
  `max` as main critic when not author, fallback `minimax/minimax-m4` or `moonshotai/kimi-k3.1-pro`);
  template `## do` carries the genre-governed writing rule.
- `wiki/learnings.md` §2: replaced the 2026-12-21 `scale`/`receipt` bullet with **Separate
  verification from display, or provenance becomes a style bug** (2026-12-21, 2026-12-22).
- Included the pending 2026-12-21 plain `MIT` revert (`LICENSE`, `pyproject.toml`, `README.md`,
  `foundation.md`). No project names anywhere. Projects distilling ini refresh `foundation.md`,
  `AGENTS.md` (roles + writing line) and `wiki/learnings.md` §2.
