# User stories and acceptance criteria

| Role and need | Testable acceptance criterion |
|---|---|
| Architect choosing a design | Compare whole-document and minimized examples. The changed field list and corresponding model and queue findings appear with old and new values. |
| Finance owner reviewing automated posting | Add a direct edge from the model to the ledger. The checker returns a failure and a concrete bypass path. |
| Privacy engineer investigating a timeout | The hidden handler passes the normal path and surfaces a queue canary on the forced failure. The minimized handler passes both paths. |
| Reviewer contributing a lesson | A valid correction proposes a data-only rule. A broad rule that regresses an existing example is ineligible. The owner decides whether to merge it. |
| Auditor gathering evidence | An assessment-plan URI yields OSCAL observations linked to the JSON report. Each run includes a timestamp and immutable input fingerprint. |
| CI maintainer enforcing review | Empty or malformed input returns 1. A failed or unknown technical observation returns 2 and leaves evidence. Completed passing observations return 0. |

A useful pilot backlog includes a configuration-to-brief adapter, a maintained field taxonomy, and independent validation cases for each workload family. Extend targets only after naming a maintainer and defining how to recognize missing evidence.
