# Operations and incident response

**Exit codes.** A review or probe returns 0 when all evaluated checks pass, 2 for a failure or unknown result and 1 for an input or execution error. Replay returns 2 for an ineligible candidate. Compare produces a change report and returns 0 for valid input, even when a design regresses. Use review for enforcement.

**Evidence handling.** Run each review into a new directory. Evidence files are assembled before the review bundle is published. Preserve the release commit, runner identity, source revision, JSON file, rule set and parent plan with artifacts in access-controlled storage. A local digest identifies content; signing or write-once retention is an operator responsibility. Scope decisions may still be open after a technical pass.

**Troubleshooting.** An unknown result can mean an unknown field classification, missing graph path or unobserved sink. Inspect the subject ID. A missing plan reference in the output means no assessment-plan URI was supplied. For failed replay, inspect both false positives and false negatives. For optional local inference, confirm the named model is already installed and the listener is bound to localhost. Rerun with the deterministic proposer to isolate a model connection problem.

**Rollback.** Pin the Action and rules to reviewed revisions. If a lesson produces false alerts, revert the activating rule change, rerun the earlier release against the same brief and compare both reports. Preserve both results with the incident or change record. Break-glass exceptions should have an owner, reason, expiry and compensating check in the organization's change system.

**Execution boundary.** Run only trusted Python probe adapters. Loading an adapter executes Python. The supplied Action reviews structured data only. Use isolated unprivileged runners for third-party PRs. Keep enforcement logic and approved policy under independent review. Run probes for trusted code with synthetic inputs in an isolated environment.
