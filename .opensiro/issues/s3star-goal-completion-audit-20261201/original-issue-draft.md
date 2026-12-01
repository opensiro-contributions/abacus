# Proposal: optional independent goal-completion audit for Abacus — Opensiro VSM architecture review

## Proposal in the project's own terms
Could Abacus support an optional independent goal-completion audit? Currently `goal_update` directly marks a persistent goal complete after the coding model decides it has verified the objective. A separately configured read-only auditor could inspect objective-specific evidence and return actionable findings before agent-requested completion, without changing manual goal controls.

**What exists today:** [goal state](https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/goal.rs#L127-L225), [model roles](https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/roles.rs), [read-only explore workers](https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/subagent.rs). The [Safety reviewer](https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/safety.rs) judges action permission, not objective satisfaction.
**What may be missing:** Independent evidence decision tied to exact goal and workspace revision, with corrective feedback returned to the next turn.
**Closest existing project-native solution:** Self-verification, discretionary explore worker or human inspection.
**Existing discussion:** Visible Issue/PR list showed no equivalent. [Checkpoint PR #18](https://github.com/empero-org/abacus/pull/18) and [concurrent reads PR #19](https://github.com/empero-org/abacus/pull/19) address different tasks. All visible Issues and PRs were screened; the open technical PR diffs were checked for goal completion/audit paths. No equivalent was identified within that bounded scope.

## How we reached this proposal — Opensiro VSM assessment
OpenSiro examines organizational functions and decision ownership, not product quality.
**Historical assessment:** [accepted Index assessment](https://github.com/opensiro/vsm-harness-index/blob/713e642236bae089da23b402e414b4f08064a183/assessments/ab/abacus.md), Index commit 713e642236bae089da23b402e414b4f08064a183, blob 12b8323ee49be619857fcd5365f02512415b548c, reviewed 2026-11-29, original review ref f14a3292680867dd619a44e437b2d31b3b34f623; Profile 0.2.4, Methodology 0.3.8.
**Boundary:** One coding session and directly launched workers; terminal, app-server, headless persistent goal.
**Current original HEAD:** [79f7a72](https://github.com/empero-org/abacus/commit/79f7a7292bf061323cb93d1394487df57d8b7b99), observed 2026-12-01; historical grades are not current reassessment.
| Key | Function | Historical state | Evidence or limitation |
| --- | --- | --- | --- |
| **S1 · Operations** | Units doing work | A | Coding loop |
| **S2 · Coordination** | Inter-unit conflict control | A | Worktrees and patch feedback |
| **S3 · Current management** | Present commitments | A(P) | Persistent goal and human controls |
| **S3* · Independent audit** | Independent corrective evidence | — | No verified independent outcome loop |
| **S4 · Future adaptation** | External/future change | — | Memory/cron alone insufficient |
| **S5 · Identity/policy** | Ultimate authority | — | Operator controls |
These are ownership modes, not ranks: `A` autonomous ownership; `C` first-party construction for developer-composed autonomous ownership; `P` supported parent ownership; `A(P)` and `C(P)` independently evidenced additional parent modes; `—` no material first-party path within the boundary; `?` unresolved evidence.
## Why this particular construction?
**Whole-repository prioritization:** Native role resolution, worker isolation and goal continuation make this narrower than redesigning coordination, adaptation or governance. Maintainer interest NOT_STATED.
**Construction hypothesis:** S3*=— -> S3*=C. Proposed future constructor only.
**Native building blocks:** GoalState, role resolver, read-only worker semantics.
**Minimal proposed addition:** Explicitly configured audit actor, separate read-only evidence inspection, structured accept/rework/unverifiable result and revision-bound receipt.
**Scope exclusions:** No required service, automatic model selection, or change to human /goal done and pause/clear.
## Proposed approach and validation
1. Add optional developer-configured goal-audit role with separate context and read-only access to relevant evidence.
2. On agent-requested completion, evaluate the exact goal revision and workspace evidence independently. Use the existing role resolver and read-only worker semantics, without implicit fallback to the coding actor. Bind the audit receipt to the goal ID, objective revision and relevant evidence digest. Return rework findings to active goal loop; pause on unavailable/invalid audit; reject stale acceptance. Preserve human controls and disabled mode.
3. Test rework then acceptance, stale evidence, unavailable auditor and headless/ordinary goals. No tests run.
**Hypothesized benefit:** Fewer premature goal completions.
**How to falsify:** Equivalent native path exists or audit findings cannot affect later operation.
**Cost status:** NOT_MEASURED.
## Feedback requested
Would this fit Abacus's small inspectable core, or is an existing simpler mechanism preferable?
Maintainers decide product fit; no adoption of VSM required.
## Three independent ways to participate
Improve this harness if wanted; challenge the open specification where our mapping is wrong; or explore a legally permitted domain fork.
## Research attribution and AI disclosure
[Opensiro Upstream](https://github.com/opensiro/upstream) · [VSM Profile](https://github.com/opensiro/vsm-harness-profile) · [VSM Skills](https://github.com/opensiro/vsm-harness-skills) · [VSM Index](https://github.com/opensiro/vsm-harness-index)
**AI involvement:** Prepared with AI assistance. No implemented constructor, new accepted grade, independent human validation, or measured cost improvement is implied.
