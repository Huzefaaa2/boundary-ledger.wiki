# Architecture vision

A platform engineer should be able to ask what changed in an architecture and receive a review that points to the exact data flow, its owner and the relevant policy. The review belongs beside the infrastructure or application change so a reviewer can challenge the design while the author can still change it.

The unit of review is a workload. Its architecture owner maintains the graph. Privacy and Finance own their applicability decisions. Engineering owns the behavior of its adapters. An assurance lead accepts evidence into the organization's assessment process. A central platform team can maintain shared patterns and reviewed rules in a protected repository.

Version 0.1 delivers one structured Azure invoice pattern, two interchangeable field policies plus a queue extension, an approval-path check, local application probes, and two standard interchange formats. Broader graph discovery and organization-wide reporting are potential extensions. They need real workload inventory and accountable custodians.

Measure the pilot with the percentage of material design changes represented in the brief, reviewer minutes per change, escaped sensitive-data paths discovered by a drill, and the rate at which reviewers overturn findings. Record the baseline before making the check required.
