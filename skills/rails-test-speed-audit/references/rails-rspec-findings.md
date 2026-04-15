# Rails + RSpec Speed Findings Reference

Use this reference when interpreting profiler output or when profiling is incomplete and you need article-backed heuristics.

## Global Issues First

The strongest lesson from the Evil Martians material is to hunt suite-wide drag before optimizing isolated spec files. File-level rankings become more useful after you identify broad problems that tax nearly every example.

Check for:

- high GC time or visible memory growth
- coverage overhead from test coverage tooling or coverage mode
- encryption or blind-index work that is realistic for production but unnecessarily expensive in test
- support files or framework hooks that add global per-example cost

## File-Level Ranking

`TPSProf` is most useful when you interpret it as payoff, not just as a shame list for the slowest file.

Prioritize files that combine:

- low or mediocre tests-per-second
- a high example count
- repeated setup or data creation patterns

A very slow small file can matter less than a medium-slow large file.

## Common Local Bottlenecks

Look for these patterns in high-value files:

- heavy `before` or `before(:each)` setup
- expensive shared context or shared setup
- large factory cascades or unnecessary `create_list`
- boundary-condition tests that create many records instead of directly targeting the boundary
- object-space, descendant, or reflection scans inside helpers or matchers
- retry or backoff tests that call real `sleep`
- helper code that registers callbacks, hooks, or monkey patches with wide test impact

## Interpreting Weak Signals

Use inferred findings when repo structure strongly suggests a known bottleneck, but label them clearly. Examples:

- coverage is always required in test boot and the suite is broadly slow
- encryption gems are enabled in test and setup is expensive
- support files pull in large helper trees before every run
- factories are deeply nested and high-volume create patterns show up in suspicious specs

## Reporting Guidance

Order findings by expected payoff:

1. global bottlenecks
2. high-payoff files
3. local code smells
4. lower-confidence heuristics

For each finding, keep the distinction clear:

- `Measured`: backed by profiler output or concrete command results
- `Mixed`: partly measured, partly inferred
- `Inferred`: based on code/config patterns and known findings

## Delegated Execution Reminder

When the app is not runnable from the current shell:

- ask for the command the user normally uses to run RSpec
- request one profiling command at a time
- adapt based on returned output instead of dumping a long script
