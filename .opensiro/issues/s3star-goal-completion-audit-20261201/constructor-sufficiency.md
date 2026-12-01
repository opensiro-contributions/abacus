# Abacus — native S3* construction contract
**Canonical storage:** opensiro-contributions/abacus@opensiro/meta:.opensiro/issues/s3star-goal-completion-audit-20261201/constructor-sufficiency.md.
**Level 1 / Human decision Issue:** [issue.md](issue.md).
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Stage:** PLAN_ONLY. **DRAFT — NOT PUBLISHED**
## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/goal.rs; CLI, app-server and headless goals in one coding session; external providers and maintainer governance excluded.
**Target transition:** S3*=— -> S3*=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** S1 produces evidence, S2 integrates patches, S3 owns goal continuation, S3* audits, S4/S5 unchanged.
**Function witness:** Separate auditor chooses accept/rework/unverifiable from inspected evidence; rework findings reach next operation; human retains controls.
**Counterfactual owner test:** Without explicitly configured auditor, runtime cannot independently decide criterion satisfaction.
**Possible methodological negative control:** Safety reviewer judges permission not completion; explore is discretionary.
**Contributor / maintainer priorities:** NOT_STATED.
## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/goal.rs#L127-L225 goal_update sets status; after_turn repeats active goals.
**Closest existing solution:** https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/subagent.rs read-only explore; https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/roles.rs role resolver; https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/src/safety.rs permission review.
**Relevant original Issues/PRs:** #18 rollback and #19 concurrent reads; bodies and file lists read, open technical PR diffs screened; no equivalent found within bounded scope; no equivalent advertised.
**On-top distinctness:** Neither checkpoint nor read batching constructs an independent completion decision.
**Source ambiguity / rights blockers:** Open technical PR diffs screened; no equivalent found within bounded scope; owner ACTIVE/ALLOW.
## 3. Minimal complete S3* first-party C construction
**Required property:** Developer composes independent outcome audit owner with read-only evidence and corrective feedback to ongoing goal.
| Native seam | Proposed edit | Legitimate owner and closure |
| --- | --- | --- |
| roles.rs and subagent.rs | explicit goal_audit role; fresh read-only context; no implicit fallback | auditor chooses accept/rework/unverifiable |
| goal.rs and agent.rs | intercept agent completion; bind receipt to goal ID, objective revision and relevant workspace evidence digest; stale or forged results rejected | rework returned to agent, unavailable pauses, accepted receipt permits completion; human override unchanged |
**Architectural C-sufficiency argument:** Manual explore is optional and lacks bound receipt. Safety reviewer has wrong function. Native role plus guarded completion avoids a required external service. Developer defines evidence criteria and independently configured actor, checks actual artifacts rather than self-report. Receipt is produced by trusted runtime, not by coding actor; revalidate goal and workspace revisions before completion.
**Explicit non-goals:** No S3 transfer, auto model selection, mandatory audit, external service, new governance.
**Implementation dependency graph:** role + receipt → shared completion interception → feedback → native tests.
## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** See [roadmap.md](roadmap.md); implement only complete audit path and authority binding.
**P2:** NONE.
**Alternative path:** manual explore and human review.
**Stop:** equivalent existing path, ineffective feedback, impossible binding or owner prohibition.
## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** https://github.com/empero-org/abacus/blob/79f7a7292bf061323cb93d1394487df57d8b7b99/CONTRIBUTING.md cargo fmt --all -- --check; cargo clippy --all-targets -- -D warnings; cargo test --all-targets.
**Positive functional closure:** Scripted auditor rejects unmet criterion; returned finding causes tool action; accepts repaired pinned evidence; goal completes.
**Independent alternative (where applicable):** Accept satisfied criterion; reject deficient evidence; decision not fixed transition.
**Negative authority and compatibility (where applicable):** stale/forged receipt, unavailable audit pauses, no fallback; disabled mode and human /goal done unchanged.
**Matched native alternative:** self-verification on same goal; compare false completion, tokens, latency, effort. Tests NOT_RUN.
## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** Equivalent native independent audit, or no corrective evidence into operation.
**Validation state:** NOT_RUN
**Ownership of truth:** Profile semantics; Skills classification; Index accepted assessment; original implementation; receipt case decisions.
**Cost status:** NOT_MEASURED.
**Next permitted action:** Verify exact history and source, payload and consent; no code or publication.
**Human backlink:** [issue.md](issue.md).
**case receipt:** [roadmap.md](roadmap.md).
**AI disclosure:** Prepared with AI assistance, no independent human review or tests.
