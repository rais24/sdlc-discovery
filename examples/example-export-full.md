> **Note:** This is a sample of the **raw Markdown export** the form produces (_Export Markdown_) with every question answered, for a hypothetical 8-person team (Acme Corp). It is the verbose worksheet behind the doc; see [`example-output.md`](./example-output.md) for the trimmed, committable `docs/SDLC.md`, and [`example-team-sdlc-skill/SKILL.md`](./example-team-sdlc-skill/SKILL.md) for the Claude-skill export.

# SDLC Discovery

_Generated 2026-06-03T14:22:10.000Z_

**Progress:** 27 of 27 questions answered.

---

## 1. Mission & non-goals

_Defines what this document does and does not decide. Without this, every later question becomes "well, depends what we are trying to achieve."_

### Q1.1 Doc owner of record (one named person)

_Rationale: Documents without an owner die. One named owner has decision authority on disputes about doc content. Not a committee, not a role — one person._

**Answer:** Jane Smith (CTO)

### Q1.2 Operating philosophy in one sentence

_Rationale: Distills the whole doc into a memorable principle. When in doubt, this is the sentence engineers fall back on. The best ones are testable — you can check whether a behaviour matches._

**Answer:** Every change ships through staging within 48h, never direct to prod, with one auditable trail per deploy.


## 2. Environments & access

_The matrix of who can do what, where. Make the access boundaries explicit so wrong-env writes and off-the-books prod changes have no cover._

### Q2.1 Canonical environment table — list every data store, compute service, and frontend URL per environment

_Rationale: A single source of truth for env identifiers prevents the "which ref is which?" mistakes that lead to wrong-env writes. The table belongs at the top of the doc._

**Answer:**
```
Production: rds:prod-us-east-1 · ECS prod · app.acme.com
Staging: rds:staging · ECS staging · staging.acme.com
Dev: rds:dev-shared · Docker · localhost:3000
```

### Q2.2 Production write access — persistent for seniors, or break-glass-only?

_Rationale: Persistent prod write access is a common root cause of off-the-books direct-dispatch migrations. Tightening it is one of the highest-leverage governance moves in this document._

**Answer:** Break-glass — request → approval → audit → revoke


## 3. Branching & merge policy

_Turn the feature → staging → main flow into enforceable policy — what each branch represents, how it merges, and what gates protect main._

### Q3.1 Required PR target — must every PR target `staging`, never `main`?

_Rationale: Formalise this and back it with branch protection rules. Production incidents are often attributable to a staging→main release accumulating days of drift._

**Answer:** Yes — always staging

### Q3.2 Minimum reviewer count before merge to main

_Rationale: Main is production. A higher bar than staging is appropriate — otherwise the release moment gets the same review burden as a tiny PR._

**Answer:** 2 reviewers minimum

### Q3.3 Required CI checks on `main`

_Rationale: List exactly which checks block merging to main. Keeping this list short is one of the highest-leverage CI-cost and velocity wins._

**Answer:**
```
migration-drift
schema-validation
lint-typecheck
```


## 4. Local development standards

_What every developer is expected to do BEFORE pushing. Pre-push hooks can enforce most of this — formalising it reduces "works on my machine" surprises._

### Q4.1 The "ready to push" checklist (what a dev confirms before pushing)

_Rationale: A checklist is the cheapest, highest-impact quality intervention. Goes in the SDLC and is enforced by a pre-push hook where possible._

**Answer:** lint, typecheck, test:changed, migration-drift, gitleaks


## 5. Code review & quality gates

_What blocks merge, how fast review happens, and how AI-authored code is treated. Pick the small set of rules that actually matter._

### Q5.1 Review SLA — first response within how long?

_Rationale: A review SLA is the difference between a 1-day PR and a 1-week PR. Pick something realistic given team size and timezone spread._

**Answer:** 4 working hours

### Q5.2 AI-generated code — does an AI-authored PR get the same human review as a human-authored one, more, or less?

_Rationale: In an AI-driven workflow the human reviewer is the "loss function" — the gate that catches a bad AI assumption before it ships. The volume of AI-authored code makes it tempting to wave through; decide deliberately rather than by default._

**Answer:** Same gate — human review + all CI checks, regardless of author


## 6. Database migration governance

_The elephant. Most multi-hour deploy incidents are migration-governance failures: off-the-books direct writes, out-of-order constraints, non-idempotent SQL. This is where the SDLC pays back._

### Q6.1 Source of truth for the schema

_Rationale: When the repo and DB disagree, which one wins? This is the foundation question — every other migration rule flows from it._

**Answer:** migrations/ folder (file = truth)

### Q6.2 Policy on direct prod DB writes (Management API, SQL editor, agent `apply_migration`)

_Rationale: Off-the-books direct prod writes (a SQL fix applied via DB tooling or agent dispatch with no paired commit) are the single most common source of schema/code drift. Tightening this is the single biggest migration-governance win._

**Answer:** Banned by default; allowed with named authoriser + paired commit within 4 hours

### Q6.3 Idempotency checklist — what must every migration use?

_Rationale: Migrations commonly fail on mechanical issues — a CREATE OR REPLACE changing a return type, or a nested-$$ parse bug. These are mechanical checks that belong in a linter or pre-commit hook._

**Answer:**
- CREATE OR REPLACE for functions
- CREATE INDEX IF NOT EXISTS
- DROP POLICY IF EXISTS before CREATE POLICY
- Dollar-quote tags must be unique within the file (no nested $$ collisions)

### Q6.4 Rollback strategy per migration — required header comment?

_Rationale: Forward-only is the realistic stance for most Postgres setups. But a one-line "how would you reverse this" forces the author to think about reversibility before writing._

**Answer:** Yes — every migration must have a `-- Rollback:` section in its header


## 7. CI/CD pipeline architecture

_Where each check runs and what couples to what. Keep on CI only what truly needs VCS context; never let the frontend ship against a half-migrated DB._

### Q7.1 Frontend deploy coupling — gate frontend rebuild on db-migrations success?

_Rationale: A classic incident: db-migrations fail, edge functions skip, but the frontend redeploys regardless — serving new JS that expects a schema that does not exist. Gating closes that gap._

**Answer:** Yes — frontend must not redeploy if db-migrations failed


## 8. Release cadence & approvals

_How often staging promotes to main, and what deliberate gate sits before prod. Tighter cadence = smaller releases = lower per-release risk._

### Q8.1 Target staging → main cadence

_Rationale: Accumulated drift is what makes releases dangerous. Frequent releases mean each one has a tiny diff and a tiny blast radius._

**Answer:** Twice-weekly (Tue/Thu)

### Q8.2 Approval gate on main — manual click before deploy fires?

_Rationale: A manual approval gate adds a deliberate moment between "merge" and "production deploy fires." Trivial to set up; massive risk reduction when something looks wrong at the last second._

**Answer:** Yes — manual approval gate required for production deploy (e.g. GitHub Environments)


## 9. Rollback & incident protocol

_What you reach for when a deploy goes half-applied. Decide the meaning of "rollback" and the line where you stop and escalate — before the incident, not during it._

### Q9.1 Rollback definition — what does "roll back" actually mean here?

_Rationale: "Roll back" is a slippery term — it can mean reverting code, restoring DB state, or both. Postgres migrations are effectively forward-only, so be explicit._

**Answer:** Revert the merge commit on main + redeploy

### Q9.2 Decision tree — when to STOP and escalate vs forward-fix

_Rationale: A clear "stop" line saves the team from agent-driven or panic-driven hotfix cascades._

**Answer:** STOP if 2+ hotfix attempts failed, the next fix touches prod data, the failure is not understood, or customers report impact.


## 10. Observability & on-call

_How anyone knows the system is broken, and who responds. An incident needs a known first-responder, not a hope that someone is watching the channel._

### Q10.1 On-call rota

_Rationale: Without a documented rota, "who responds at 2am?" has no answer. Even a basic primary/secondary rota is enough._

**Answer:** Primary: weekly rota (Jane/Alex/Sam). Secondary: opposite. Handoff Mondays 09:00 UTC.


## 11. Exception & escalation flow

_When the standard SDLC must be bypassed. The exceptions become the new normal if they have no protocol — codify the emergency path._

### Q11.1 Genuine emergency protocol (sub-1-hour patch needed)

_Rationale: The emergency protocol IS the SDLC during a crisis. Documenting it ahead of time prevents "what do we do?" being the bottleneck._

**Answer:**
```
1. Declare in #incidents
2. Jane or Alex approves
3. Hotfix off main
4. Deploy to main
5. Post-event PR within 24h
6. Retro within 7 days
```


## 12. Metrics & continuous improvement

_What gets measured improves. Pick a small set of metrics that create a real feedback loop on release health._

### Q12.1 DORA metrics to track

_Rationale: DORA metrics are the de-facto standard. Tracking even one creates a feedback loop. Pick at least the two that matter most for the team's current pain._

**Answer:**
- Deploy frequency
- Change failure rate (% releases that need hotfix or rollback)


## 13. Living-doc rules

_How this document stays alive. Most SDLC docs die because they are written once and never reviewed. Pick the rule that makes staleness obvious._

### Q13.1 Update cadence

_Rationale: A forced cadence is the only thing that keeps docs current. Incident-driven means the doc improves but only after pain._

**Answer:** Quarterly review + after every incident


## 14. AI-Driven Development Lifecycle (AI-DLC)

_Where AI sits in your build process — what it proposes, where a human must approve, and how much autonomy each task gets. Framed on AWS's AI-DLC and the autonomous-agent practices of AI-DLC 2026 (which build on Anthropic's harness-design research). Skip this section if AI is not part of your workflow._

### Q14.1 AI posture — where on the spectrum is the team today?

_Rationale: AI-DLC distinguishes the AI-Assisted era (AI merely augments) from the AI-Driven era (AI orchestrates planning and decomposition, humans approve), and is explicit that current AI is not yet reliable enough to be safely autonomous. Naming your posture sets the expectation behind every rule below._

**Answer:** AI-Driven — AI proposes plans / decomposition / designs; humans validate and approve

### Q14.2 Human approval gates — at which junctures MUST a human validate AI output before work continues?

_Rationale: AI-DLC's central safeguard is human validation acting as a "loss function" — catching and pruning wrong or wasteful work before it snowballs downstream. Decide explicitly where the gate sits rather than letting it be implicit per-engineer._

**Answer:**
- Task decomposition (the plan), before execution
- Architecture & design decisions (ADRs)
- Generated code, before merge
- Deployment / release to production

### Q14.3 Per-task operating mode — how do you decide how much human involvement a given task/Bolt gets?

_Rationale: AI-DLC 2026 splits human involvement into three modes per task — Supervised (human approves each step; novel/high-risk work), Observed (human watches in real time and can interrupt; creative/subjective work), and Autonomous (AI iterates within boundaries; well-defined, verifiable work). Default to more supervision when uncertain: it is easier to loosen control than to recover from an autonomous mistake._

**Answer:** Per task: Supervised (HITL), Observed (OHOTL), or Autonomous (AHOTL) by risk & clarity

### Q14.4 Completion Criteria — before AI runs autonomously on a task, are there programmatically verifiable "done" conditions that gate it?

_Rationale: AI-DLC 2026 — echoing Anthropic's harness research on "sprint contracts" and generator/evaluator separation — makes programmatic Completion Criteria the thing that unlocks safe autonomy: the agent loops against quality gates ("backpressure") and cannot declare done until they pass. Without machine-checkable criteria, an autonomous agent will confidently report success on mediocre work, because models are poor judges of their own output._

**Answer:** Yes — every autonomous task has machine-checkable criteria (tests, coverage, perf/security thresholds) that block "done" until met


