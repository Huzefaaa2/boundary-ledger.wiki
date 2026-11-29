# Invoice review walkthrough

1. Generate the starting brief with `python -m boundary_ledger init --variant hidden-copy --out out/start.json`. You can also start with `examples/hidden-copy.json`. Check the seven scope decisions with the indicated owners.
2. Run `python -m boundary_ledger review out/start.json --out out/baseline`. The base rules return three passes. The system has no configured queue check at this point.
3. Run `python -m boundary_ledger probe examples/hidden_handler.py --out out/observed.json`. On the failure path, the generated marker reaches the queue. The command returns 2. It writes the sink, path and detection result while keeping the marker value out of the report.
4. Attribute the miss to an unexamined queue destination. Use `python -m boundary_ledger propose examples/reviewer-correction.json --out out/candidate.json`. Optionally provide `--ollama-model MODEL` for an installed local model. The workbench checks the draft against the reviewed field scope.
5. Run `python -m boundary_ledger replay out/candidate.json fixtures/held-out.json`. Inspect the six labels and add independent cases from your team. A candidate is eligible when correct predictions increase and no previously correct case regresses. Eligibility is a recommendation. Approve the change through normal review.
6. Run `python -m boundary_ledger review out/start.json --rule out/candidate.json --out out/reviewed`. Expect one failure on flow `on-error`. Replace the payload with an event identifier, as in `examples/minimized.json`.
7. Compare the two designs with `python -m boundary_ledger compare out/start.json examples/minimized.json --rule out/candidate.json --out out/delta.json`. Generate fresh design evidence and run the minimized handler. Expect four design passes and two passing local probe paths.

For OSCAL output, add `--assessment-plan https://your-assurance-host.example/plans/invoice.json` to a review. Supply your real plan URI in production. The CLI records the reference without fetching it. The plan must identify the selected local control IDs.
