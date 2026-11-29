# Where and how to use the product

**Architecture review board.** For a proposed AI service, compare the whole-document and minimized designs. Give the board the changed flows, the destination owners and the open scope decisions. A decision record should include the selected design hash and rationale.

**Cloud platform team.** Start with a service that has an external inference endpoint, an observability sink and a retry path. Modify the included brief to reflect its actual flows. Map each node owner to a team and review the graph against deployment configuration before using the result in CI.

**Finance technology.** Ask which routes from an intake or model can reach financial posting. Add an alternative direct route to the demo and the approval-path check shows a bypass. An actual sign-off workflow still needs authenticated approvers, separation of duties, and evidence from the deployed service.

**Privacy engineering.** Use a unique synthetic marker in an adapter for the workload. Exercise one normal request and a forced failure. A queue observation can reveal a retained copy even when the approved design names only an event identifier. Expand tests to backups, support exports and dead-letter processing where relevant.

**Assurance team.** Bring an existing OSCAL assessment plan that covers your local check IDs. Export the observations, reconcile scope, record environment and test period, and attach human and operational evidence separately. The local output includes a timestamp, rule and input fingerprints and named owners.
