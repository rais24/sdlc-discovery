# Methodology

The questions in this form weren't picked arbitrarily. They came out of a real production incident and the post-mortem that followed, plus best practices drawn from AWS's AI-Driven Development Lifecycle (AI-DLC), the autonomous-agent practices of AI-DLC 2026, and Anthropic's harness-design research. The form ships a deliberately tight set of ~27 high-impact questions — the ones that settle a real dispute or prevent a specific failure mode; lower-leverage questions were cut. This document explains the design rationale: why these sections, why these questions, and what failure mode each one targets.

## The originating incident

A small engineering team running a typical modern stack (Postgres, edge functions, single-page frontend, Slack-driven ops) accumulated 16 days of unreleased work on a staging branch. When the staging→main promotion finally happened, three distinct failure modes surfaced simultaneously:

1. **Direct production write with no committed file.** A bug had been fixed weeks earlier by applying a SQL function update directly to production via an agent tool. The fix worked but never landed in the repo, leaving production's migration tracking table holding a "version" that didn't exist in source control. The release pipeline saw a remote-only version and refused to apply anything.

2. **Out-of-order migration ordering.** Several migrations dated weeks before the release sat in the repo unsent to production. The migration tool refused to insert "before-frontier" files without a force-apply flag, which the pipeline didn't use on the production branch.

3. **Constraint violation against existing data.** A migration added a `CHECK` constraint on a category column. It worked on staging (where the data was simpler) but failed on production where 22 rows had categories not in the new constraint's allowlist.

A fourth lurking issue — a Postgres dollar-quote collision in a `DO $$ … $$` block containing a `$$SELECT…$$` literal — surfaced as a parse error mid-deploy.

Each failure was fixable. Each one took 30–60 minutes to diagnose and patch. The cumulative effect was a half-deployed production state for several hours, with the team scrambling.

The release eventually landed, but a clear pattern emerged: **the team's SDLC practice had grown ad-hoc, and the cost was paid in incident time once the gap accumulated enough latent issues**.

## What this form is and isn't

**It is:** a forcing function to surface decisions that engineering teams typically make implicitly. Each question represents a fork in the road — pick a side, document it, hold to it.

**It isn't:** a maturity model, a benchmark, or a graded assessment. Filling it in does not produce a score. There are no "correct" answers — only answers that match your team's actual operating context.

## How the 14 sections map to failure modes

Each section is named after a part of the SDLC, but each one is really targeting a specific class of failure mode that the form's authors have seen repeatedly.

| § | Section | Targets failure mode |
|---|---|---|
| 1 | Mission & non-goals | "We assumed the SDLC doc would cover X" — scope disputes |
| 2 | Environments & access | "Who has the prod password?" "Who deployed to staging at 2am?" |
| 3 | Branching & merge policy | Squash vs merge confusion; force-push surprises; main-bypass hotfixes |
| 4 | Local development standards | "Works on my machine" / no shared dev fixtures / inconsistent pre-push |
| 5 | Code review & quality gates | CI sprawl (40+ workflows); required-check timeouts; missing tests for hot paths |
| 6 | Database migration governance | The originating incident — every sub-question is a different scar |
| 7 | CI/CD pipeline architecture | Runaway CI costs; vendor lock-in; nobody knows what runs where |
| 8 | Release cadence & approvals | Accumulating release backlogs; "we'll ship next sprint"; no release owner |
| 9 | Rollback & incident protocol | Half-applied deploys; nobody knows the rollback procedure |
| 10 | Observability & on-call | Deploy fails silently; nobody on-call; alerts go to a dead Slack channel |
| 11 | Exception & escalation flow | The break-glass path becomes the normal path |
| 12 | Metrics & continuous improvement | Drift uncaptured; "things feel slower" not "deploy frequency dropped 30%" |
| 13 | Living-doc rules | The SDLC doc itself goes stale, sometimes within months |
| 14 | AI-Driven Development Lifecycle (AI-DLC) | AI ships code/tests nobody reviewed; no approval gates or completion criteria, so autonomous agents self-approve mediocre work; wrong autonomy level for the risk; context-window degradation; velocity metrics that no longer mean anything; shadow-AI with unbounded access |

## Why a questionnaire instead of a template

Templates are easy to copy-paste and harder to actually live by. The teams that follow their SDLC are the ones that argued through every question on it. The form's structure — question, rationale, trade-offs — is deliberately designed to surface disagreements early, so they're settled before code is written under a doc that nobody reads.

The questions are also intentionally **opinionated about format**. There is no "skip this question" button. If something genuinely doesn't apply, write that as the answer ("N/A — we don't use feature branches"). Even non-applicability is a deliberate choice worth documenting.

## Why rationale + trade-offs for every question

Without rationale, questions read like a bureaucratic form. Engineers fill them in defensively, picking the safest-looking option. With rationale visible, they fill them in deliberately — because they understand what each answer prevents.

Trade-offs panels prevent a different failure: the "obvious" answer that isn't obvious at all. Multi-choice questions where one option seems clearly best often have hidden costs that only experienced operators recognise. Listing pros/cons next to each option means the operator's experience is captured in the document, not just in their head.

## Why some questions are open-text rather than multi-choice

Multi-choice constrains the answer to options the form author anticipated. For questions where the answer space is unbounded (e.g. "what's your operating philosophy in one sentence?"), forcing a choice would produce shallow answers.

Open-text questions include a `note` field instead of a `tradeoffs` table — the note describes what good answers include, without restricting them.

## Why no question dependencies

Forms with conditional logic ("if you answered Y to Q3, skip Q4") are tempting but fragile. The form deliberately presents all questions to all users because:

1. Sometimes seeing a question reveals you'd answered a previous one wrong
2. Conditional skipping hides assumptions about what your answers mean
3. The form is meant to be discussed, not just filled in — and discussion benefits from seeing the whole structure

If a question genuinely doesn't apply to your context, document why in the answer field. That's signal.

## Why no real-time multi-user collaboration

The form is a worksheet, not a wiki. Two people filling in independently produce two perspectives — discuss those in your team's normal tooling (Slack, video call, GitHub PR comments on the exported Markdown).

Real-time collaboration in a tool like this tends to bias toward the loudest voice in the room. Async fill-in, then group review of the exported Markdown, gives quieter contributors equal weight.

## What "good" looks like after filling it in

A well-filled form has:

- **Concrete names, not roles.** "Jane Smith" not "the engineering lead."
- **Numbers, not adjectives.** "Every PR within 4 working hours" not "fast review."
- **Honest about gaps.** "No on-call rota today; plan to set one up by Q2" beats fabricating one that doesn't exist.
- **Disagreements visible.** If two answers contradict (e.g. §3 says "always staging" but §11 allows direct prod hotfixes), the contradiction is explicit. The doc owner reconciles.

Filled forms that read like a Greek chorus of "TBD" or "we'll figure this out later" are a signal that the workshop needs more time, not that the questions are bad.

## What "good" looks like after the SDLC doc is published

A doc derived from this form should be:

- **Shorter than this form.** The form has rationale and trade-offs. The doc has decisions and rules. Cut the explanation.
- **Linked to from onboarding, the README, and the wiki home.** A doc nobody reads might as well not exist.
- **Versioned in the repo, reviewed via PR.** Treat doc changes with the same rigor as code changes.
- **Revisited on a forced cadence.** §13 captures the cadence; honour it.

## Where the questions came from

Most are distilled from post-incident reviews — situations where the absence of a written rule led to confusion, drift, or outage. Specific sources:

- **Sections 6 (migrations) and 9 (rollback)** lean heavily on the originating incident described above
- **Section 7 (CI/CD)** draws from cost-shifting exercises where teams moved scheduled jobs off CI runners onto cheaper alternatives
- **Section 2 (environments)** draws from access-audit exercises common during compliance reviews
- **Section 8 (release cadence)** is based on DORA research about deploy frequency / lead time
- **Section 10 (observability)** is influenced by SRE / on-call literature
- **Section 14 (AI-DLC)** and the AI-aware questions woven into §5, §7, §10, §12 are framed on AWS's *AI-Driven Development Lifecycle (AI-DLC)* method definition — reversing the human/AI conversation, human validation as a "loss function", Intent→Unit→Bolt decomposition, design technique in the core, and AI risk governance — extended with the autonomous-agent practices of **AI-DLC 2026** (per-task operating modes HITL/OHOTL/AHOTL, programmatic Completion Criteria & backpressure, context economy / the "Dumb Zone" and "19-agent trap", and agent-era delivery metrics), which in turn build on **Anthropic's harness-design research** (generator/evaluator separation, sprint contracts, context resets over compaction)

If you find a question that doesn't match your operating context, the answer is usually to write your context into the answer field, not to delete the question.

## What's not in the form

Deliberate omissions:

- **Security policy** — separate domain, deserves its own questionnaire
- **Hiring / team structure** — out of SDLC scope
- **Product / business decisions** — out of SDLC scope
- **Specific tools / vendors** — the form is tool-agnostic by design
- **Compliance frameworks (SOC 2, ISO 27001)** — frameworks have their own checklists; the form captures the practice underneath, not the audit artifacts on top
- **Cost / infra budget** — too org-specific to ask generically; reference it from §7 if relevant

## Future evolutions

Candidates for future versions:

- **Question dependencies** as opt-in (some teams want them)
- **Multi-user merge** via a simple "import + merge" mode that diff's two JSON exports
- **Conditional pre-fills** that suggest answers based on stack (e.g. "you said you use Supabase → here are sensible defaults for §2")
- **Output validators** that flag obvious contradictions in the exported Markdown
- **Per-section workshop facilitator guides** explaining how to run the discussion

Contributions welcome via PR.
