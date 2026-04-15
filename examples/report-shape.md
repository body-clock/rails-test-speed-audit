# Report Shape Example

The final report should be ordered by expected payoff:

1. global bottlenecks
2. high-payoff low-TPS files
3. local code smells with clear remediation value
4. lower-confidence heuristics

Each finding should include:

- `Finding`
- `Evidence class`: `Measured`, `Mixed`, or `Inferred`
- `Evidence`
- `Likely cause`
- `Recommendation`
- `Expected payoff`
- `Confidence`

Example finding:

```text
Finding: Coverage setup adds broad per-example overhead
Evidence class: Measured
Evidence: test-prof event timing shows coverage-related work on most examples, and the suite slows down when coverage is enabled.
Likely cause: coverage tooling is active in the test boot path.
Recommendation: narrow or defer coverage setup in test, then re-measure.
Expected payoff: high
Confidence: high
```

If the environment is incomplete, the report should still be explicit about what is missing and end with a short `Next measurements to collect` section.
