---
name: fspm-find-critical-path
description: "Find the activity chain driving a milestone date and test which schedule changes can actually shorten it."
---

# Find the critical path

1. Use a dependency graph with durations and an explicit finish milestone. Resolve missing predecessors, loops and resource order assumptions before calculating.
2. Calculate the earliest finish through the longest dependent chain and check float against the milestone. If several chains have no float, retain all of them.
3. Try a specific change to scope, sequencing or availability and recalculate. Review near-critical chains and new resource conflicts before proposing a shorter date.

Return the controlling chains, original and revised milestone forecasts, and the assumptions that could change the result.

## Source

Original procedure adapted from Andreas Johannsen, Anne Kramer, and Daniela Stokar von Neuforn, *Foundations for Software Project Management in Classic and Agile Environments* (Springer, 2026), Chapter 5, §5.7.3, pp. 124–125.
