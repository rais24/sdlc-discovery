---
name: sdlc-discovery
description: >-
  Run the SDLC Discovery exercise inside Claude instead of by hand in the HTML
  form. Reads the target repo to auto-answer the factual sections (environments,
  branching, CI/CD, migrations), interviews the user only for the genuine
  opinion/policy calls, and writes a trimmed, committable docs/SDLC.md. Use when
  someone wants to "run the SDLC discovery", "generate our SDLC doc", "fill in
  the questionnaire", or refresh an existing SDLC.md.
---

# SDLC Discovery (Claude-driven)

This skill turns the static `index.html` questionnaire into a guided, repo-aware
interview. The HTML form makes a human answer the questionnaire from scratch;
this skill does the heavy lifting — it pre-answers everything it can infer from
the codebase, asks the human only what genuinely needs a human decision, and
produces the final document **and** an enforceable `team-sdlc` Claude skill.

## Source of truth for questions

The canonical question bank lives in `index.html` in this repo, in the
`SECTIONS` array (14 sections, a curated set of ~27 high-impact questions, each
with `text`, `rationale`, `type`, `options`, and `tradeoffs`/`note`). **Always
read the current `SECTIONS` array** rather than relying on a remembered count —
questions change.

Parse it once at the start:

1. Read `index.html` and locate `const SECTIONS = [ ... ];`.
2. Treat each entry as `{ id, title, purpose, questions[] }`; each question is
   `{ id, text, type, rationale, options?, tradeoffs?, note? }`.
3. `type` is one of `text | textarea | radio | checkbox | select | number`.

If `index.html` is not present (skill copied into another repo), fall back to
`examples/example-export-full.md`, which contains every question + rationale.

## Workflow

Run in four phases. Keep the user in control at every gate — this exercise
produces *policy*, and a wrong default that nobody noticed is the failure mode.

### Phase 1 — Scan the repo and auto-answer factual questions

Before asking the user anything, investigate the repository and pre-fill the
answers you can justify from evidence. Cite the file/line you inferred from.

| Section | What to look for in the repo |
|---|---|
| §2 Environments | `.env*`, `docker-compose*`, IaC (`terraform/`, `*.tf`), `supabase/config.toml`, hosting config (Railway/Vercel/Fly), deploy URLs |
| §3 Branching | `.github/` branch-protection hints, `CODEOWNERS`, default branch, existing branch names, merge-commit style in `git log` |
| §4 Local dev | `package.json` scripts, `.githooks/`, `Makefile`, seed scripts, `CONTRIBUTING.md` |
| §5 Code review | `.github/workflows/*.yml` (classify gating vs informational), `CODEOWNERS`, required-check config |
| §6 Migrations | `migrations/` or `supabase/migrations/`, naming/timestamp scheme, idempotency patterns, rollback headers |
| §7 CI/CD | every workflow in `.github/workflows/`, crons, concurrency blocks, deploy jobs |
| §10 Observability | Sentry/PagerDuty config, healthcheck endpoints, cron registries |
| §14 AI-DLC | `.claude/`, `CLAUDE.md`, `.cursor/`, agent configs, AI tooling in CI |

Produce a **draft answer sheet** marking each question as `inferred` (with
evidence), `needs-confirmation`, or `human-only` (opinion/policy — no repo
evidence can settle it, e.g. release cadence, review SLA, approval gates).

### Phase 2 — Interview, section by section

For each section, in order:

1. Show the section `purpose`.
2. Present your inferred answers for confirmation ("I read X from `file:line`,
   so I set Q2.1 to …— correct?"). Batch these; don't ask one at a time.
3. For `human-only` questions, ask the question, show the `options` and the
   `tradeoffs`/`note` so the user decides with the trade-offs visible (this is
   the value the HTML form's trade-off panel provides — preserve it).
4. Record answers keyed by question `id`.

Use the `AskUserQuestion` tool for the opinion calls with discrete `options`
(radio/select/checkbox). Use plain prose for `textarea`/`text` answers.

Skip §14 entirely if the user says AI is not part of their workflow (the
section's `purpose` says so explicitly).

### Phase 3 — Generate outputs

Write these outputs:

1. **`.claude/skills/team-sdlc/SKILL.md`** — *the primary output*. An
   enforceable Claude skill encoding the team's decisions, so the heavy lifting
   (applying/enforcing the SDLC before merges, migrations, releases, and
   AI-agent runs) happens inside Claude rather than a CI pipeline. Match the
   format of `examples/example-team-sdlc-skill/SKILL.md`: frontmatter
   (`name: team-sdlc`, a `description` listing the trigger moments), a prime
   directive (the operating philosophy), a "when to apply" list, the decisions
   grouped by section, and a "how to enforce" block.
2. **`docs/SDLC.md`** — the human-readable *trimmed* document: decisions only,
   no rationale or trade-offs, in the house style of
   `examples/example-output.md`. Include a header block (owner of record, review
   cadence, effective date, last revised). This is the source of truth the skill
   mirrors.
3. **`docs/sdlc-discovery-export.md`** *(optional, on request)* — the verbose
   raw export (every question + rationale + answer), matching
   `examples/example-export-full.md`. The worksheet behind the doc.

Match the export format exactly when producing the verbose file: per question
`### Q{section}.{n} {text}`, then `_Rationale: …_`, then `**Answer:** …`
(arrays render as bullet lists; multi-line answers render in fenced code blocks).

### Phase 4 — Land it

Offer to open a PR (`docs: add/refresh SDLC.md`) so the team reviews it like any
other change. Merge = adoption, per the README's Stage 4.

## Refresh mode

If `docs/SDLC.md` already exists, this is a **quarterly review**, not a cold
start: read the existing doc, re-scan the repo, and surface only the **deltas**
(new workflows, changed branch protection, migrations added, drift between the
doc and reality). Present each drift as "doc says X, repo now does Y — update?"
Don't re-interview settled questions.

## Guardrails

- Never invent factual answers. If you can't find evidence and it's not a
  human-only opinion, ask.
- Repo evidence beats assumptions; quote `file:line`.
- The doc encodes policy. Surface, don't silently default, any answer that
  weakens a safety gate (e.g. "no review on prod deploys").
- Keep the trimmed doc short — opinions in the form become rules in the doc.
