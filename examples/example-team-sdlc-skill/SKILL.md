---
name: team-sdlc
description: >-
  Apply this team's SDLC rules (branching, code review, database migrations,
  CI/CD, release cadence, rollback, on-call, and AI-DLC). Use before opening or
  merging a PR, before writing or applying a database migration, before
  promoting staging to main / releasing, during an incident or rollback, and
  when running AI agents or generating code on this repository.
---

# Team SDLC — enforced by Claude

_Generated from the SDLC Discovery questionnaire on 2026-06-03T14:22:10.000Z._  
_Decision owner of record: Jane Smith (CTO)._

## Prime directive

> Every change ships through staging within 48h, never direct to prod, with one auditable trail per deploy.

When a request conflicts with a rule below, stop and surface the conflict to the user — do not silently route around it.

## When to apply this skill

- Before opening or merging a PR (branching, review, CI gates).
- Before writing or applying a database migration (the highest-risk area).
- Before promoting staging → main or releasing (cadence + approval gate).
- During an incident, half-deploy, or rollback.
- When running AI agents or generating code/tests on this repo.

## Rules

### 1. Mission & non-goals

- **Doc owner of record (one named person):** Jane Smith (CTO)
- **Operating philosophy in one sentence:** Every change ships through staging within 48h, never direct to prod, with one auditable trail per deploy.

### 2. Environments & access

- **Canonical environment table:**
  Production: rds:prod-us-east-1 · ECS prod · app.acme.com
  Staging: rds:staging · ECS staging · staging.acme.com
  Dev: rds:dev-shared · Docker · localhost:3000
- **Production write access:** Break-glass — request → approval → audit → revoke

### 3. Branching & merge policy

- **Required PR target:** Yes — always staging
- **Minimum reviewer count before merge to main:** 2 reviewers minimum
- **Required CI checks on `main`:**
  migration-drift
  schema-validation
  lint-typecheck

### 4. Local development standards

- **The "ready to push" checklist (what a dev confirms before pushing):** lint, typecheck, test:changed, migration-drift, gitleaks

### 5. Code review & quality gates

- **Review SLA:** 4 working hours
- **AI-generated code:** Same gate — human review + all CI checks, regardless of author

### 6. Database migration governance

- **Source of truth for the schema:** migrations/ folder (file = truth)
- **Policy on direct prod DB writes (Management API, SQL editor, agent `apply_migration`):** Banned by default; allowed with named authoriser + paired commit within 4 hours
- **Idempotency checklist:**
  - CREATE OR REPLACE for functions
  - CREATE INDEX IF NOT EXISTS
  - DROP POLICY IF EXISTS before CREATE POLICY
  - Dollar-quote tags must be unique within the file (no nested $$ collisions)
- **Rollback strategy per migration:** Yes — every migration must have a `-- Rollback:` section in its header

### 7. CI/CD pipeline architecture

- **Frontend deploy coupling:** Yes — frontend must not redeploy if db-migrations failed

### 8. Release cadence & approvals

- **Target staging → main cadence:** Twice-weekly (Tue/Thu)
- **Approval gate on main:** Yes — manual approval gate required for production deploy (e.g. GitHub Environments)

### 9. Rollback & incident protocol

- **Rollback definition:** Revert the merge commit on main + redeploy
- **Decision tree:** STOP if 2+ hotfix attempts failed, the next fix touches prod data, the failure is not understood, or customers report impact.

### 10. Observability & on-call

- **On-call rota:** Primary: weekly rota (Jane/Alex/Sam). Secondary: opposite. Handoff Mondays 09:00 UTC.

### 11. Exception & escalation flow

- **Genuine emergency protocol (sub-1-hour patch needed):**
  1. Declare in #incidents
  2. Jane or Alex approves
  3. Hotfix off main
  4. Deploy to main
  5. Post-event PR within 24h
  6. Retro within 7 days

### 12. Metrics & continuous improvement

- **DORA metrics to track:**
  - Deploy frequency
  - Change failure rate (% releases that need hotfix or rollback)

### 13. Living-doc rules

- **Update cadence:** Quarterly review + after every incident

### 14. AI-Driven Development Lifecycle (AI-DLC)

- **AI posture:** AI-Driven — AI proposes plans / decomposition / designs; humans validate and approve
- **Human approval gates:**
  - Task decomposition (the plan), before execution
  - Architecture & design decisions (ADRs)
  - Generated code, before merge
  - Deployment / release to production
- **Per-task operating mode:** Per task: Supervised (HITL), Observed (OHOTL), or Autonomous (AHOTL) by risk & clarity
- **Completion Criteria:** Yes — every autonomous task has machine-checkable criteria (tests, coverage, perf/security thresholds) that block "done" until met

## How to enforce

1. Read the relevant rule(s) for the action at hand before acting.
2. If the action would violate a rule, refuse and explain which rule and why.
3. For migrations: verify the idempotency and rollback rules before proposing SQL.
4. For releases: confirm the approval-gate and cadence rules are satisfied.
5. For AI-driven work: respect the approval gates and per-task operating mode.
6. The team SDLC document remains the source of truth; this skill mirrors its decisions.
