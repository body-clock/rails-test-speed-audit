---
name: rails-test-speed-audit
description: Audit an existing Rails codebase with an RSpec suite for the highest-value test speed improvements using test-prof profiling, delegated command execution when the app is not runnable from the current shell, and a prioritized report that separates measured findings from inferred recommendations.
---

# Rails Test Speed Audit

## Overview

Use this skill when a user wants to speed up an existing Rails test suite and needs a serious audit rather than generic advice. Focus on empirical profiling first, then add article-backed heuristics when the repo shows patterns that match known bottlenecks.

This skill is for Rails + RSpec only. It produces a prioritized report and does not change the target repo in v1.

## Workflow

1. Confirm the target repo looks like Rails + RSpec.
2. Decide whether to use direct execution or delegated execution.
3. Check whether `test-prof` is available.
4. Run a small profiling ladder: global issues first, then TPS ranking, then targeted deep profiling.
5. Cross-check the repo against the bundled reference.
6. Produce a prioritized report ordered by expected payoff.

## Detect The Repo Shape

Confirm the repo has Rails and RSpec signals before going deeper:

- `Gemfile`
- `config/application.rb`
- `spec/`
- `spec/rails_helper.rb` or `spec/spec_helper.rb`
- `bin/rspec` or an obvious project-specific RSpec entrypoint

If the repo does not look like Rails + RSpec, say so plainly and stop rather than improvising a generic Ruby audit.

## Execution Modes

### Direct

Use direct execution only when the current shell can plausibly run the target app's RSpec commands. Start with light probes before heavier profiling.

### Delegated

If the app appears to run in another environment, or direct execution is not viable, ask the user for the command they normally use to run RSpec. Keep that phrasing generic.

In delegated mode:

- generate one profiling command at a time
- wait for the output before proposing the next command
- adapt the next step based on the result

### Blocked

If you cannot determine how the suite is run, ask for the minimum missing information needed to proceed. Do not keep guessing or repeating failed commands.

## `test-prof`

Prefer `test-prof` for profiling.

- If it is present, use it.
- If it is missing and you can change the repo, ask permission before installing it.
- If it is missing and the user must run commands elsewhere, explain the tradeoff and ask whether they want to install it there or proceed with a reduced audit.

Without `test-prof`, you can still inspect repo structure and configuration, but the audit should clearly say that the strongest measurements are missing.

## Profiling Ladder

Run the smallest sequence that can reveal the highest-value bottlenecks.

### 1. Environment And Config Probes

Inspect the test setup for likely suite-wide drag:

- coverage tools and coverage mode
- encryption or blind-index setup that may be production-grade in test
- `factory_bot` support and heavy helper loading
- expensive global hooks in RSpec support files
- retry or backoff helpers that may sleep in test

### 2. Global Profiling Pass

Look for broad issues before focusing on individual files. The Evil Martians workflow emphasizes this because suite-wide problems can distort every file-level result.

Prioritize signs of:

- high GC pressure
- memory growth
- coverage overhead
- encryption overhead
- globally expensive callbacks, helpers, or framework hooks

### 3. TPS Ranking Pass

Use `TPSProf` to rank files by likely payoff. Do not rank only by raw slowness.

A file with mediocre TPS and many examples can offer more savings than an extremely slow file with only a handful of examples.

### 4. Targeted Deep Profiling

Profile a small number of high-value files more deeply to locate the real cause. Typical suspects:

- expensive `before` or per-example setup
- pathological shared setup
- excessive factory creation
- object-space, descendant, or reflection scans
- helper code that registers expensive hooks
- retry logic that sleeps

### 5. Static Cross-Check

Read [references/rails-rspec-findings.md](references/rails-rspec-findings.md) when you need the known bottleneck patterns, profiler interpretation hints, and article-backed heuristics.

Use static evidence to:

- strengthen measured findings
- produce inferred findings when profiling is incomplete

## Command Strategy

Prefer short commands with clear purpose. In delegated mode, request them one at a time.

Typical command sequence:

1. verify the RSpec command path
2. verify whether `test-prof` is installed
3. run a lightweight global profiling pass
4. run `TPSProf`
5. run a targeted profiler on a few suspicious files

If the suite is very large, favor partial measurements that can still rank likely wins over demanding a full exhaustive pass immediately.

## Findings To Look For

Pay close attention to the high-value patterns highlighted in the Evil Martians articles:

- suspiciously high GC time or memory pressure
- coverage overhead
- encryption or blind index cost that is unnecessary in test
- low-TPS files with meaningful aggregate savings potential
- expensive global hooks or helper registration
- repeated setup that should be shared or hoisted safely
- shared setup that is itself too expensive
- large `create_list` usage for boundary tests
- retry or backoff code that sleeps
- expensive object-space, descendant, or reflection scans

## Output

The final report must be ordered by expected payoff:

1. global bottlenecks
2. high-payoff low-TPS files
3. local code smells with clear remediation value
4. lower-confidence heuristics

Each finding must include:

- `Finding`
- `Evidence class` as `Measured`, `Mixed`, or `Inferred`
- `Evidence`
- `Likely cause`
- `Recommendation`
- `Expected payoff`
- `Confidence`

Be explicit about what was actually measured versus what was inferred from code and config.

## When Evidence Is Incomplete

Still produce a partial report if the environment is hard to access or profiling is incomplete. In that case:

- label uncertain findings accurately
- explain what data is missing
- end with a short `Next measurements to collect` section

## Style

Be skeptical of generic Rails testing advice that is not tied to repo evidence or a strong known pattern. The report should help a team decide what to fix first, not dump a grab bag of best practices.
