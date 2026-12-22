# ini — agent contract

ini is a live cookiecutter for AI agents: a repository of knowledge in the shape of a fresh
repository. It is its own first project: the knowledge it carries is the knowledge it obeys, and
its product is the harness in `ci/`.

## entry (every session)

1. Read the tiers in order: `objective.md` → `foundation.md` → `domain.md` →
   `code-standard.md`.
2. Read `now.md` and the **latest prompt at the bottom of `log/mat.md`**: that is the task.
3. Read the skill whose trigger matches (table below), then only the files the task needs.
4. Close the round: `uv run python -m ci gates` and `--prove` green, `now.md` rewritten,
   `log/agt.md` appended.

Steering: `objective > foundation > domain > code-standard > gates and behaviour tests >
implementation`.

## the round

A round runs from a prompt to a green tree, and the logs are how a later session replays it. Two
voices, never mixed: `log/mat.md` is the director's — the prompt in his words, appended before the
round starts — and `log/agt.md` is the agent's — what changed, what was measured, what was
declined, one entry per round. `now.md` is the only compression of both; the anchors steer, the
logs and `now.md` record.

**Verify the prompt before working.** Restate, in a few lines, the task as taken: what is in scope,
what is out, the constraints that bind it. Check it against the log, then build. A mis-read prompt
is the expensive failure — the whole round is built on it — and a restatement that costs three
lines catches it before the first edit. Ask when the restatement and the prompt disagree.

## what is special here

- **Three audiences.** `foundation.md`, `code-standard.md`, `wiki/learnings.md` and `skills/` are
  read by every agent in every project that carries them, so each line costs context everywhere.
  `skills/kickoff/templates/` becomes a new project's anchors and starter `wiki/conjectures.md`.
  `ci/` becomes every project's harness. ini's own anchors (this file, `objective.md`, `now.md`,
  `domain.md`, `log/`) are replaced in a copy; `wiki/conjectures.md` holds ini's own live bets.
- **A gate change ships with its witness**, and `--prove` stays 13/13 (or N/N): a gate that cannot
  be seen to fail is not merged.
- **Projects distil ini; they never link to it.** No dependency, no submodule, no recorded commit.
  A change here reaches a project only when an agent reads ini and brings it in, in that project's
  terms. Say in the commit what a project must do (a new skill row, a new rule meeting old code).
- **Promotions arrive from projects** (`harvest`): generalise, strip project names a public
  repository should not carry, and pay for added lines by removing weaker ones.
- Templates carry `.tmpl` so no tool reads them as code; `{{key}}` is the only placeholder syntax.
- **Publishable.** No project, client or employer names anywhere in the repository, logs included;
  evidence keeps its date and loses its source.

## roles and models

A default, not a law: the roles are portable, the routes are config. `skills/kickoff` and
`skills/harvest` write the project's own table when it takes ini in; this one is the fallback when a
project names none. Prefer open, routable models (`foundation.md` §sovereignty), and let the route
that won on your own work, not on a leaderboard, keep the row. A route is `vendor/model`, and its
`:effort` suffix is the tier the route is bought at; a provider that wants the bare name drops the
prefix. A retired route is expected — replace the row, keep the role.

| tier | route (2026-12) | effort | billing | for |
|---|---|---|---|---|
| director | mat | — | — | direction, judgement, pushes |
| base | `deepseek/deepseek-flash` | max | per-token pool, shared | lanes, bulk, extraction, drafts |
| capable | `gemini/gemini-helium` or `gemini/gemini-4-neon` (plan; base route at limit) | high | plan | the integrator's work: plans, merges, code |
| wisdom | `gemini/gemini-4-neon` (plan; base route at limit) | xhigh | plan | judgement nothing cheaper can make |
| critic | `deepseek/deepseek-flash` (main, if not author; else `minimax/minimax-m4` or `moonshotai/kimi-k3.1-pro`) | max | per-token pool | review, adversarial passes |

The critic is dynamic: whichever family did not write what is judged, never the author's — a
runtime pairing, so no gate can hold it (`deepseek/deepseek-flash` at `max` when it did not author;
else another family). While the Gemini plan is at its limit, capable and wisdom use the base route.
Billing is two purses, not one: bulk never runs on a plan,
a strong per-token route is never spent on bulk, and a row's billing moves only with that row
(`skills/delegate`). The default pattern is **none** — one session, direct; delegation or a swarm
only when the task earns it.

## skills

The skills every copy keeps:

| skill | use when |
|---|---|
| `kickoff` | a project starts or its bet changes |
| `mode` | writing or changing code: make it work, make it right, practice |
| `review` | a change, plan or artifact needs a critic from another family |
| `delegate` | work could fan out: roles, patterns, briefs, integration |
| `restructure` | reshaping code without changing behaviour |
| `compress` | a round ends, or code, docs or skills have grown |
| `dream` | logs outpace docs or wiki, or `wiki/conjectures.md` stalls: replay, pair, judge |
| `harvest` | a lesson holds beyond one project, or a project takes in ini |

## don't

- Don't add a gate without a witness, or a skill without trimming one when the knowledge is near budget.
- Don't make ini depend on an agent harness or become an installable package: skills are plain
  files, and the gates run from the tree.
- Don't pin a vendor into a skill or a gate: models, routes, effort and billing live in the
  project's `## roles and models` table alone.
- Don't commit or push unless mat says so. `main` takes others only as a pull request he approves;
  he commits on `main` directly.

## commands

```
uv sync
uv run python -m ci gates             # ini judged by itself
uv run python -m ci gates --prove     # every witness rejected
uv run pytest                         # the behaviour suite (starts copies in tmp and gates them)
uv run python -m ci domain --write    # re-render domain.md
```
