# rails-test-speed-audit

`rails-test-speed-audit` is a Codex skill for auditing an existing Rails app with an RSpec suite for the highest-value speed improvements.

It is intentionally narrow:

- Rails + RSpec only
- profiler-first
- `test-prof`-driven when available
- supports delegated execution when the app cannot be run directly from the current shell
- separates measured findings from inferred recommendations

## Install

Clone this repository somewhere on your machine, then copy or symlink the skill directory into your Codex skills path:

```sh
mkdir -p ~/.codex/skills
ln -s /path/to/rails-test-speed-audit/skills/rails-test-speed-audit ~/.codex/skills/rails-test-speed-audit
```

If you prefer copying instead of symlinking, copy the same `skills/rails-test-speed-audit` directory from your clone into `~/.codex/skills/rails-test-speed-audit`.

## What It Does

The skill starts by checking that the target repo looks like Rails + RSpec, then chooses direct or delegated execution.

The audit flow is:

1. confirm the repo shape
2. probe for `test-prof`
3. run profiling from broad to narrow
4. rank likely wins by expected payoff
5. report what was measured versus what was inferred from code and config

The output is a prioritized report, not code changes to the target app.

## Invocation Examples

Use it when you want a focused test-speed audit:

```text
Audit this Rails + RSpec app for test-suite speed bottlenecks using rails-test-speed-audit.
```

```text
Run a profiler-first Rails test speed audit and separate measured findings from inferred recommendations.
```

```text
If the app cannot run directly here, switch to delegated execution and ask for the command I normally use for RSpec.
```

## Example Output

See:

- [Direct mode](examples/direct-mode.md)
- [Delegated mode](examples/delegated-mode.md)
- [Report shape](examples/report-shape.md)
