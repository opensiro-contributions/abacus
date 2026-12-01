# Abacus — independent persistent-goal completion audit (Opensiro roadmap)
**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**
**One-sentence proposal:** Opt-in independently composed persistent-goal completion audit, bound to goal and workspace evidence; return corrective findings before agent completion.
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md).
**Working fork:** opensiro-contributions/abacus.
**Case:** .opensiro/issues/s3star-goal-completion-audit-20261201 on opensiro/meta.
## 1. Why Opensiro and central accepted VSM assessment
Research hypothesis, not proven cost reduction.
**ACCEPTED HISTORICAL INDEX — not current-HEAD grades or proposed after-states**
`S1=A · S2=A · S3=A(P) · S3*=— · S4=— · S5=—`
https://github.com/opensiro/vsm-harness-index/blob/713e642236bae089da23b402e414b4f08064a183/assessments/ab/abacus.md, reviewed 2026-11-29, Profile 0.2.4 / Methodology 0.3.8.
**Repository-wide audit:** https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/README.md; all six functions screened via repository inventory and focused source review; not line-by-line.
| Function | Historical state | Current owner/closure | Rank |
| --- | --- | --- | --- |
| **S1 · Operations** | A | agent loop/general workers | NO_TARGET |
| **S2 · Coordination** | A | worktree collision feedback | DEFER 2 |
| **S3 · Management** | A(P) | goal_update and human controls | DEFER 3 |
| **S3* · Independent review** | — | permission review, discretionary explore; self-completion | P0 1 |
| **S4 · Adaptation** | — | memory/cron not adaptive ownership | DEFER 4 |
| **S5 · Policy** | — | parent controls | NO_TARGET |
States are ownership categories, not quality ranks.
**Priority rationale:** narrow native goal completion seam.
**Deliberate exclusions / methodology challenge:** parent controls goal; intentional omissions UNKNOWN.
**Contributor / maintainer interests (OPTIONAL):** NOT_STATED.
## 2. Selected construction hypothesis and operator outcome
**Target transition:** S3*=— -> S3*=C
**Function-specific disturbance:** HYPOTHETICAL: incomplete goal marked complete.
**Proposed C capability (P0):** Opt-in independently composed persistent-goal completion audit, bound to goal and workspace evidence; return corrective findings before agent completion.
**Best native operator alternative:** self-verification, discretionary explore, human inspection.
**Expected user benefit:** HYPOTHETICAL fewer premature completions.
**Architectural sufficiency argument:** explicit independent actor inspects pinned evidence, returns verdict; rework reaches later turn.
## 3. Existing native work versus missing construction
**Track A — native coverage:** https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/goal.rs#L198-L225, roles.rs, subagent.rs, safety.rs; #18 rollback and #19 concurrent reads, bodies and files inspected, open technical PR diffs screened; no equivalent found within bounded scope.
**Track B — independent on-top C construction:** reuse roles and read-only explorer; intercept agent-requested completion.
**Distinctness and falsifier:** safety permission/rollback are not completion audit; equivalent independent outcome closure refutes need.
## 4. Priorities and minimum sufficient result
- **P0:** Opt-in independently composed persistent-goal completion audit, bound to goal and workspace evidence; return corrective findings before agent completion.
- **P1:** Explicit auditor role, fresh read-only context, no implicit fallback, stale-evidence rejection, bounded failure path; retain human controls.
- **P2:** NONE
**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT at design stage, not shipped.
## 5. Proposed acceptance and stop gates
**Future positive test:** auditor rejects unmet criterion, returns feedback, accepts repaired evidence.
**Future negative test:** stale evidence, unavailable owner, forged result, human override and disabled mode.
**Proposed falsifier:** completion bypass or no corrective feedback.
**Validation state:** NOT_RUN
## 6. Independent paths
**Original-native contribution:** optional extension to role and goal runtime.
**Profile / Skills:** no evidenced change.
**Domain fork:** separate permission required; attribution.
## 7. Cost hypothesis
NOT_MEASURED: matched false completion, latency, tokens, effort.
## 8. Decision / handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Decision reason / next permitted step:** architectural hypothesis; ACTIVE/ALLOW by explicit owner RESUME; exact history/payload and publication consent gates required.
**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md).
**Rights and publication:** modified MIT attribution; no outward publication, implementation, or Index change.
**AI disclosure:** Prepared with AI assistance; no native tests or independent human review.
