# SDLC Discovery

A **single-file, self-contained, interactive questionnaire** that helps engineering teams produce a real, opinionated Software Development Life Cycle document. 117 questions across 14 sections covering branching, code review, database migrations, CI/CD, release cadence, incident response, AI-driven development practices, and more — each with rationale and pros/cons for every option.

Built for small-to-medium engineering teams that have grown ad-hoc and need to formalize their development, deployment, and release practices without a 6-week consulting engagement.

![Self-contained · No build · MIT](https://img.shields.io/badge/self--contained-no_build-37bd7e?style=flat) ![117 questions](https://img.shields.io/badge/117-questions-37bd7e?style=flat) ![14 sections](https://img.shields.io/badge/14-sections-37bd7e?style=flat)

## What it does

- **One HTML file.** No server, no build step, no dependencies. Open `index.html` in any browser.
- **117 questions, 14 sections.** Covers the full SDLC — mission, environments, branching, local dev, code review, migrations, CI/CD, release cadence, rollback, observability, exceptions, metrics, doc maintenance, and AI-driven development.
- **Every question has rationale + trade-offs.** No question is just "pick an option." You get *why this matters* and a pros/cons table for each candidate answer.
- **Auto-save to localStorage.** Every keystroke is preserved. Nothing leaves your browser.
- **Export to Markdown.** Click one button to produce a filled-in SDLC document ready to commit to your repo.
- **Export / import JSON.** For backup, sharing, or moving between machines.
- **Progress tracking.** Sidebar shows X/117 answered, per-section counts, completed sections highlighted.
- **MIT licensed.** Use, modify, redistribute freely.

## Quick start

### Option 1: just open the file

```bash
git clone https://github.com/YOUR_USERNAME/sdlc-discovery.git
cd sdlc-discovery
open index.html
```

That's it. Start filling in. Your answers save automatically.

### Option 2: host it for your team

Deploy to GitHub Pages, Netlify, Vercel, S3 — anywhere that serves static files. The included `.github/workflows/pages.yml` auto-publishes to GitHub Pages on every push to `main`.

After enabling Pages on your fork: `https://YOUR_USERNAME.github.io/sdlc-discovery/`

### Option 3: embed in your own docs site

Drop `index.html` into your `/docs` folder, `/sdlc/`, or wherever. It's truly self-contained — no external assets.

## Who is this for?

- **Engineering leaders** of teams that have outgrown ad-hoc practices and need to formalize without overengineering
- **New CTOs / VPs of Engineering** taking over an existing org and wanting a structured audit of where practice diverges from policy
- **Founders** writing the first engineering handbook
- **Platform / DevOps teams** owning deploy pipelines and wanting their decisions documented
- **Consulting engineers** doing rapid SDLC assessments for clients

## The 14 sections

| § | Section | What it covers |
|---|---|---|
| 1 | Mission & non-goals | What the SDLC doc decides + explicitly does not |
| 2 | Environments & access | The dev/staging/prod matrix; who can write where |
| 3 | Branching & merge policy | Branch flow, merge styles, branch protection |
| 4 | Local development standards | Pre-push checks, dev env shortcuts, seed data |
| 5 | Code review & quality gates | CI checks (gating vs informational), review SLA |
| 6 | Database migration governance | Direct-write policy, idempotency, ordering, rollback |
| 7 | CI/CD pipeline architecture | What runs where; shifting load off CI |
| 8 | Release cadence & approvals | Promotion cadence, release-train ownership, approval gates |
| 9 | Rollback & incident protocol | Half-deploy recovery, escalation, comms |
| 10 | Observability & on-call | Alerting, dashboards, rota |
| 11 | Exception & escalation flow | Emergency protocols, break-glass writes |
| 12 | Metrics & continuous improvement | DORA + repo-specific tracking |
| 13 | Living-doc rules | Update cadence, decision log, onboarding |
| 14 | AI-Driven Development Lifecycle (AI-DLC) | AI posture, human approval gates, per-task operating mode (HITL/OHOTL/AHOTL), completion criteria & backpressure, decomposition, Bolt cadence, design-in-core, mob rituals, artefact memory, context economy, AI risk governance |

Each section ends with a clear mapping to the corresponding section of the target SDLC document.

## How to use it well

The form is designed to be used in **stages**, not in one sitting:

### Stage 1 — Solo pass (~2 hours)
One owner (CTO, engineering lead, platform owner) fills in the factual sections (§2 environments, §3 branching, §10 observability) and drafts opinions on the rest.

### Stage 2 — Async review
Export JSON, share in a team channel. Engineers comment on draft answers.

### Stage 3 — Workshop (~2 hours)
The contested sections — usually §6 (migrations), §8 (release cadence), §9 (rollback), §11 (exceptions) — get group attention. Form on screen, debate the trade-offs visible right there.

### Stage 4 — Commit
Owner exports Markdown, pastes into your repo's `docs/SDLC.md`, opens a PR. Team reviews like any other code change. Merge = adoption.

### Stage 5 — Living doc
The form stays in the repo. Every quarterly review reopens it, edits, exports again, lands a new version of the SDLC doc.

## Customising for your org

The form ships with **generic** questions that work for any small-to-medium engineering team. To customize for your specific stack / language / tooling:

- **Edit `index.html` directly.** All questions are defined in a `SECTIONS` array near the top of the `<script>` tag. Add, remove, or modify entries.
- **Add organization-specific examples to placeholders.** The default placeholders reference patterns rather than specific tools — replace with your own (Supabase, AWS, Vercel, etc.).
- **Change the brand colors.** Search for `#37bd7e` (accent green) in the `<style>` block and swap to your brand color.
- **Update the page title.** Search for `SDLC Discovery —` in the `<title>` and `<aside>` elements.

See [docs/customizing.md](./docs/customizing.md) for a step-by-step walkthrough including how to add custom sections.

## Methodology

The 117 questions weren't picked arbitrarily — they came from real engineering incidents and post-mortems, plus best practices drawn from AWS's AI-Driven Development Lifecycle (AI-DLC), the autonomous-agent practices of AI-DLC 2026, and Anthropic's harness-design research. Each section addresses a specific failure mode commonly seen in teams that have outgrown ad-hoc practices.

See [docs/methodology.md](./docs/methodology.md) for the design rationale, the failure modes each section targets, and references to where the trade-off framings came from.

## What it does NOT do

- **It is not opinionated about your tech stack.** Questions are written agnostic to language, framework, hosting platform.
- **It does not enforce answers.** Filling it in produces a doc; adopting the doc is on you.
- **It is not a real-time collaboration tool.** Each user fills in their own copy; merge via JSON export/import or by discussing answers in your team's tooling.
- **It does not have user accounts, comments, or version history.** It's a worksheet. The version history of your filled-in SDLC doc lives in your normal repo (git).
- **It does not check whether your answers are good.** You can answer "no review needed for prod deploys" and it'll happily accept that. The trade-offs panel is the only nudge.

## Contributing

PRs welcome. Particularly valuable:

- **New question candidates** — if you've hit a SDLC pain that isn't covered, propose a question with rationale + trade-offs in PR description
- **Methodology improvements** — better framings for existing questions
- **Customization examples** — how you forked this for your stack/language
- **Translations** — currently English-only

Open an issue first for substantial changes so we can agree on scope.

## Limitations

- **Single-machine state.** Your answers live in your browser's localStorage. Use JSON export/import to move between machines.
- **No conditional question logic.** Answering Q6.1 = "X" doesn't hide Q6.2. Kept simple by design; could be added.
- **No multi-user merging.** Two people filling in independently can't auto-merge their answers. Discuss in your usual channels.
- **Browser data clearing wipes it.** Always export JSON before any "clear browsing data" action.

## License

MIT — see [LICENSE](./LICENSE). Free for commercial use, modify, redistribute. Attribution appreciated but not required.

## Acknowledgements

Born out of one particularly painful staging→main release where 1,500+ commits and 240+ migrations went to production in a single batch and surfaced three latent bugs simultaneously. The questions are aimed squarely at preventing that pattern.

---

**Ready to start?** Open [index.html](./index.html) and answer Q1.1.
