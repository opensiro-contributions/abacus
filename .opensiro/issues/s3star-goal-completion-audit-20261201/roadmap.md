# Abacus roadmap
## Identity and pins
- Receipt contract: proposal-gate
- Original repository: empero-org/abacus
- Original HEAD: 79f7a7292bf061323cb93d1394487df57d8b7b99
- Observed at: 2026-12-01
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/713e642236bae089da23b402e414b4f08064a183/assessments/ab/abacus.md
- Accepted assessment blob SHA: 12b8323ee49be619857fcd5365f02512415b548c
- Accepted review ref: f14a3292680867dd619a44e437b2d31b3b34f623
- Accepted reviewed at: 2026-11-29
- Accepted VSM vector: S1=A · S2=A · S3=A(P) · S3*=— · S4=— · S5=—
- System in focus: One session and directly launched workers; terminal, app-server and headless goals; exclude provider internals and maintainers.
- Accepted Profile version: 0.2.4
- Accepted Methodology version: 0.3.8
- Repository-wide source map: README, goal/agent/headless/TUI/app-server, subagent/workers/peers, safety/config/roles, memories/cron, checkpoints/recovery/session, plugins/MCP, docs, CI/tests inventoried; focused source inspection, not line-by-line audit.
## Rights and authority
Modified MIT with visible attribution, https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/LICENSE; preserve copyright, README attribution and link. CONTRIBUTING requires fmt/clippy/tests. No CLA/DCO or AI prohibition found in inspected root/.github. Owner explicitly RESUMEd in the current conversation; ACTIVE/ALLOW recorded at 038e21fae13dc6697970156d383507212981437c.
## Existing work / overlap
10 visible closed Issues and 9 PRs screened. #18 checkpoint/rollback (https://github.com/empero-org/abacus/pull/18 head b52dac78f50f5c447827d1d05c5c37a05b0eb05a); #19 concurrent reads (https://github.com/empero-org/abacus/pull/19 head a18ac8117d433354e80744cb623ee17708c93dae). All five technical open PR diffs downloaded and screened for goal completion/audit and affected runtime seams: #13, #16, #17, #18, #19; #14 README-only. No matching independent goal completion audit identified. #16 adds goal display/remote wiring, not independent outcome judgment.
## Function ownership
- S1 disposition: A historical; agent/tool loop, general workers; NO_TARGET.
- S2 disposition: A historical; worktree collision feedback, DEFER rank 2.
- S3 disposition: A(P) historical; goal_update/after_turn and human pause/clear, DEFER rank 3.
- S3* disposition: — historical; safety reviewer checks permissions, explore is discretionary, goal_update directly completes; P0 rank 1. https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/goal.rs#L198-L225
- S4 disposition: — historical; memory/cron and configured roles insufficient for adaptive owner, DEFER rank 4.
- S5 disposition: — historical; parent controls goal/mode; NO_TARGET, intentional omission UNKNOWN.
## Capability priority
- Priority rationale: Read-only worker and native role resolver make audit narrower than changing S2/S3 or broad S4/S5.
- Target transition: S3*=— -> S3*=C
- P0: Opt-in independently composed persistent-goal completion audit, bound to goal and workspace evidence; return corrective findings before agent completion.
- P1 dependencies: Explicit auditor role, fresh read-only context, no implicit fallback, stale-evidence rejection, bounded failure path; retain human controls.
- P2 optional: NONE
- Proposed C construction: Opt-in independently composed persistent-goal completion audit, bound to goal and workspace evidence; return corrective findings before agent completion.
- C sufficiency falsifier: Equivalent first-party independent audit, or coding actor can bypass/forge findings.
## Parallel contribution-on-top review
- Evaluation object: Agent-requested persistent goal completion.
- Existing-work overlap: See above; no equivalent found in bounded native Issues/PRs and diff screen.
- Our on-top contribution: Explicit auditor role, isolated evidence and guarded completion; existing provider and read-only worker semantics.
- Incremental benefit: HYPOTHETICAL fewer unsupported completions.
- Decision scope: Proposal only; human retains /goal done and pause/clear.
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: independent reject/rework/accept, stale evidence, absent owner, override and disabled mode compatibility.
- Validation state: NOT_RUN
- Proposal falsifier: No independent actual evidence, no corrective feedback, or regression.
## Implementation options
Reuse roles.rs, goal.rs and agent runtime; shared guarded completion dispatcher, no required service.
## Specification and domain alternatives
No Profile/Skills change; native extension preferred, independent experiment only if authorized.
## Cost experiment
- Cost status: NOT_MEASURED
Matched goals: false completion, latency, tokens and operator effort.
## Delivery and publication
- Result: NEEDS_EVIDENCE
- External issue: DRAFT — NOT PUBLISHED
Owner RESUME recorded; exact history and publication consent gates remain. No native tests.

- Publication review source HEAD: 79f7a7292bf061323cb93d1394487df57d8b7b99
- Publication review action: original_issue
- Publication review destination: https://github.com/empero-org/abacus
- Publication review title SHA256: f0c0e73263a8a0ffd87c0dcc928b7e05dfbf22c189618a383af36bca2f753e78
- Publication review history SHA256: c44cac829deef2d43e44b51de5585719bd2835eee5741bf1c794cd3e76d88efc
- Publication review resolution: NEW_DISTINCT_OUTCOME
- Publication review rationale: No equivalent in bounded original Issue/PR and publication history screen; independent corrective goal audit remains distinct from permission checks, rollback and read batching.
