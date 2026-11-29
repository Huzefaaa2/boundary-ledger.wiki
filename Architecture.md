# End-to-end architecture

The workbench runs as a local CLI or a read-only CI job. The enterprise application it models is separate. An Azure label in a diagram identifies the design choice. The CLI provisions no Azure resources.

```mermaid
flowchart TD
  brief["Versioned workload and scope"] --> input["Contract validation"]
  input --> calm["CALM and Mermaid views"]
  input --> engine["Field and graph evaluation"]
  rule["Approved rule JSON"] --> engine
  engine --> json["Findings and owners"]
  json --> oscal["OSCAL observations"]
  json --> md["Workflow summary"]
  handler["Trusted adapter"] --> probe["Synthetic execution"]
  probe --> event["Per-path sink observations"]
```

**Inputs.** A version-1 brief lists nodes with unique IDs, kinds, human-readable names and owners. Each directed flow names two existing nodes and enumerates the field classes it carries. Seven scope records have an owner, rationale and status. The parser rejects dangling references, duplicate fields and unknown classes. Use the literal field class `unknown` for unclassified data.

**Graph semantics.** The field checks examine the destination kind on each declared edge. The posting check searches from each modeled intake or model endpoint to each ledger. It first looks for a route avoiding all approval nodes. One such route is a failure. An unreachable ledger is unknown. A passing path describes the graph supplied by the author. It cannot detect an omitted side channel or authenticate a human approver.

**Evidence contracts.** Each review produces JSON, Markdown, a CALM 1.3 architecture, and a Mermaid graph. The optional OSCAL 1.2.1 assessment-results export identifies its parent plan and records timestamped observations with a relative link to the JSON evidence. Keep both files together. Schema validation establishes structural interoperability. Your assessment owner verifies control IDs, the referenced plan, scope and interpretation.

**Learning.** A reviewer describes a missed target and an allowed field set. The deterministic proposer constructs an allowlist, or a loopback-only Ollama endpoint drafts the same constrained representation. A separate replay compares base-rule predictions with candidate predictions on independently labeled flow examples. PR approval controls promotion. The evaluation set covers field movements and does not test arbitrary graph traversal or regulatory interpretations.

**Runtime probe.** A trusted Python adapter calls an instrumented emitter when it sends to a model, log or queue. The runner invokes it on success and failure with a fresh synthetic marker. Missing required sinks produce unknown. Encoded or transformed markers and uninstrumented sinks need additional instrumentation.

**Boundaries.** The default CLI performs no network calls. Optional inference sends the structured correction to localhost. Real legal, audit and cloud-provider decisions reside with their named owners. Add destinations and data vocabulary deliberately in the source and extend the tests with representative examples.
