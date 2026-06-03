# Example: SDLC.md derived from a filled questionnaire

This is what an SDLC document looks like after a team has filled in the form and trimmed the rationale/trade-offs explanation down to just the decisions. It's deliberately short — opinions in the form become rules in the doc.

This example is for a hypothetical 8-person engineering team running a modern web stack. Your version will look different — that's the point.

---

# SDLC — Acme Corp Engineering

**Owner of record:** Jane Smith (CTO)
**Review cadence:** Quarterly + after every prod-impacting incident
**Effective date:** 2026-01-15
**Last revised:** 2026-04-12

## 1. Mission

This document settles decisions about: branching, migrations, release cadence, on-call, code review SLA, exception flows.

Out of scope: security policy (see `docs/security/`), hiring, product roadmap.

**Operating philosophy:** Every change ships through staging within 48h, never direct to prod, with one auditable trail per deploy.

Disagree? Open a PR amending this doc.

## 2. Environments

| Env | Database | Compute | Frontend URL |
|---|---|---|---|
| Production | RDS instance `prod-us-east-1` | ECS cluster `prod` | `app.acme.com` |
| Staging | RDS instance `staging-us-east-1` | ECS cluster `staging` | `staging.acme.com` |
| Dev | RDS instance `dev-shared` | Local Docker | `localhost:3000` |

**Direct DB write access:**
- Production: Jane (CTO), Alex (Staff eng) — break-glass only
- Staging: Jane, Alex, Sam, Pat — for drift recovery only
- Dev: anyone in engineering

**Merge permission:**
- `main`: Jane, Alex
- `staging`: Jane, Alex, Sam, Pat, Robin
- `feature/*`: any engineer

**Shared service tokens to rotate to personal credentials by Q2:** `DB_ADMIN_KEY (prod)`, `DEPLOY_TOKEN_PROD`.

**Secret rotation:** quarterly. Owner: Alex.

**Mirror SLA:** every successful staging deploy auto-mirrors to dev. Failure surfaces in `#dev-alerts`.

**Production write access:** break-glass — request in `#access-requests`, Jane or Alex approves, revoked after the change.

## 3. Branching & merge policy

- Long-lived branches: `main`, `staging`. No others.
- Feature branches: `feat/<area>-<short-name>`, `fix/<short-name>`, `chore/<short-name>`.
- **Every PR targets `staging`. Never `main` except declared hotfix.**
- Merge style:
  - PR → staging: **squash**
  - staging → main: **merge commit** (preserves PR boundaries in main history)
- Minimum reviewers: 1 to staging, 2 to main.
- Required CI checks on main: `migration-drift`, `schema-validation`, `lint-typecheck`. Everything else informational.
- Required CI checks on staging: same.
- Agent branches: same CI as any other PR.
- Stale branches: auto-delete on merge.
- Force-push: forbidden on `main`, `staging`. Allowed on feature branches.

## 4. Local development

**Ready-to-push checklist** (enforced by pre-push hook):
- ☑ `npm run lint` passes
- ☑ `npm run typecheck` passes
- ☑ `npm run test:changed` passes
- ☑ `npm run check:migration-drift` passes
- ☑ No committed secrets (gitleaks scan)

**Dev shortcuts** (documented, intentional):
- Auto-login as `dev@local.test`
- Mock OAuth callbacks for Google/Microsoft
- All outbound email goes to a dev-only outbox

**Seed data:** `npm run dev:seed` (idempotent). Does not seed: real customer data, AI-generated context.

**Local DB:** supported via `docker compose up db`.

**Pair programming required:** database migrations, auth changes, production hotfixes.

## 5. Code review

- **Required gating checks:** `migration-drift`, `schema-validation`, `lint-typecheck` (3 total)
- **Informational checks:** visual regression, fixture reminder, registry diff, advisory bot
- **Review SLA:** first response within 4 working hours
- **Self-merge:** allowed for trivial PRs (typo, comment, docs-only). All others require separate merger.
- **Documentation expectations:**
  - Feature PR: update user docs
  - Backend PR: update domain documentation
  - Migration PR: include `-- Rollback:` header comment
  - Bug fix: regression test (required)

**Test coverage:** new code requires at least one test, no % target.

## 6. Database migration governance

- **Source of truth:** `migrations/` folder. Files are canonical.
- **Direct prod writes:** banned by default. Allowed only during declared incident with named authoriser + paired commit within 4 hours.
- **Agent dispatch (apply_migration tools) per env:**
  - Dev: permissive
  - Staging: allowed, paired commit within 4 hours, logged
  - Production: **forbidden** without declared incident + Jane or Alex approval + post-event PR within 24h
- **Migration size cap:** > 100 lines or touching > 3 tables → second reviewer required.
- **Migration ownership:** Alex (primary), Sam (backup). PRs touching migrations get their +1 in addition to normal reviewer.
- **Pre-flight on staging:** migration must have been on staging ≥ 24h before staging→main.
- **Out-of-order migrations:** rejected. Re-timestamp before merging.
- **Placeholder migrations:** N/A — we do not use them.
- **Constraint-adding migrations:** required pre-flight SELECT verifying no existing rows violate.
- **Idempotency checklist:** `CREATE OR REPLACE`, `IF NOT EXISTS`, `DROP POLICY IF EXISTS`, unique dollar-quote tags. Linted by CI.
- **Rollback:** required `-- Rollback:` header on every migration.
- **Migration freeze:** 24h before each staging→main release.
- **Emergency direct patch protocol:** see `playbooks/hotfix.md`.

## 7. CI/CD pipeline architecture

- **Cost target:** under $50/mo on CI runners.
- **What stays on CI:**
  - PR-time gating checks (need branch context)
  - Deploy workflows (need VCS App integration)
- **What runs off CI:**
  - Scheduled HTTP pings → pg_cron
  - Slack advisory bots → app webhooks
  - Nightly E2E → dedicated browser-runner service
  - Pre-push checks → git hook
- **Pre-push hooks:** installed by default, enforced via `.githooks/`.
- **Concurrency:** every workflow has `concurrency: { group, cancel-in-progress: true }`.
- **Cron routing rule:** DB-touching → pg_cron. HTTP-only → runner service. Urgent + needs VCS → CI.
- **Backend deploy strategy:** incremental, with baseline tag.
- **Frontend deploy:** gated on `db-migrations: success` (no half-applied deploys).

## 8. Release cadence

- **Target cadence:** twice-weekly — Tuesday + Thursday, 10:00 UTC.
- **Release windows:** no Friday releases. No releases in last 2 hours of working day.
- **Release-train owner:** weekly rota (Jane / Alex / Sam).
- **Approval gate on main:** required manual approval via GitHub Environments.
- **Pre-release smoke check:** see `playbooks/release.md`.
- **Release notes:** autogenerated from commit messages on the PR body.
- **Max PRs per release:** 20. Larger → release sooner.

## 9. Rollback & incident protocol

- **Rollback definition:** revert the merge commit on main + redeploy. DB stays forward.
- **Half-deploy recovery:** see `playbooks/hotfix.md`.
- **STOP and escalate when:**
  - 2+ hotfix attempts have failed
  - The next fix would touch production data directly
  - The failure mode is not understood
  - Customers are reporting impact
- **Comms:** declare in `#incidents`. On-call pinged. Customer status page updated by on-call within 15 min of customer impact.
- **Post-incident review:** required within 7 days. Template: `templates/incident-retro.md`. Stored in `docs/incidents/<date>-<slug>.md`.

## 10. Observability & on-call

- **Deploy alerts:** Slack + PagerDuty (deploy failures page on-call).
- **On-call rota:** weekly. Primary + secondary. Handoff Mondays 09:00 UTC in `#dev-handoff`.
- **Health dashboard:** `https://status.internal.acme.com` — reviewed every morning by on-call as part of handoff.
- **Cron registry:** weekly review of red rows by on-call.
- **Customer-impact signal:** Sentry + per-feature error rate alert.
- **Heartbeat watchdog:** → `#platform-alerts` → on-call ack within 15 min business hours.

## 11. Exception & escalation flow

- **Genuine emergency (sub-1-hour patch):**
  1. Declare in `#incidents` (any engineer)
  2. Jane or Alex approves bypass
  3. Hotfix branch off `main`, smallest change
  4. Skip review SLA — author + authoriser only
  5. Deploy directly to `main`
  6. Post-event PR within 24h
  7. Retro within 7 days
- **Direct DB writes allowed:** stuck cron disable, tracking-table reconciliation, declared incident with authoriser.
- **Direct DB writes not allowed:** bulk data, constraints, customer data without authoriser.
- **CI bypass:** allowed during CI outage > 30 min. Use `npm run predeploy` locally. Announce in `#dev-notifications`.

## 12. Metrics

- **DORA metrics tracked:** deploy frequency, change failure rate. Dashboard: `metrics.internal.acme.com/dora`.
- **CI cost dashboard:** reviewed weekly by on-call.
- **Migration drift metric:** count of orphans / out-of-order per release, charted.
- **Release retro:** every release — 5-min Slack thread.

## 13. Living-doc rules

- **Update cadence:** quarterly + after every incident.
- **Edit process:** PR with review, same flow as code.
- **Decision log:** ADR-style in `docs/decisions/`.
- **Onboarding:** required reading in first-week checklist.

## 14. AI-Driven Development Lifecycle (AI-DLC)

- **Posture:** AI-Driven — AI proposes plans, decomposition, and designs; humans validate and approve. Not autonomous.
- **Accountability:** the developer/PO who approves AI output owns it, exactly as if they wrote it.
- **Mandatory human approval gates:** task decomposition (the plan) before execution · architecture/design (ADRs) · generated code before merge · release to production.
- **Decomposition model:** AI proposes Intent → Units (loosely-coupled, independently-deployable) → tasks; humans refine.
- **Cadence:** "Bolts" measured in days — a few validated increments per week.
- **Design technique in the core:** Domain-Driven Design — bounded contexts, aggregates, domain events.
- **Collaboration ritual:** mob session (PO + devs + QA) refining AI-proposed requirements/designs on a shared screen.
- **Artefact memory:** intents, stories, domain models, ADRs, and test plans are persisted in the repo and linked for backward/forward traceability.
- **Risk governance:**
  - Every AI plan references applicable Risk Register IDs before execution.
  - SAST + dependency/license scan gate all AI-generated code.
  - GDPR review required for any Unit touching customer PII.
  - Alex signs off risk before any prod release.
- **Approved tooling:** Claude Code (IDE + CLI) and Copilot inline. AI may run in local dev + CI, never in prod ops without an incident declaration. AI must never see prod secrets, customer PII, or `DB_ADMIN_KEY`. Standard `plan→approve→execute` loop in `docs/ai/workflow.md`. Owner: Sam.
- **Per-task operating mode:** chosen per Bolt by risk & clarity — Supervised (HITL) for novel/high-risk (new algorithms, schema migrations), Observed (OHOTL) for creative/subjective (UI/UX), Autonomous (AHOTL) for well-defined verifiable work (CRUD, docs, mechanical refactors). Default to more supervision when unsure.
- **Completion Criteria:** every autonomous task carries machine-checkable "done" conditions (tests pass, coverage, perf/security thresholds) that gate it. The agent loops against these (backpressure) and cannot self-declare done. The workflow is the audit trail.
- **Context & orchestration economy:** role-scoped, lean context and few focused agents; keep context utilization out of the "Dumb Zone" (~40–60%); avoid many-agent scaffolding that loses context at every handoff.

---

## Linked playbooks

- `playbooks/release.md` — step-by-step every release follows
- `playbooks/hotfix.md` — half-deploy recovery
- `playbooks/rollback.md` — full rollback procedure
- `templates/incident-retro.md` — post-incident review template
