# Direct Mode Example

Use direct mode when the current shell can run the target app's RSpec commands.

Typical flow:

1. confirm the repo looks like Rails + RSpec
2. check whether `test-prof` is available
3. run a light global profiling pass
4. run `TPSProf`
5. deep-profile a few suspicious files

Example audit request:

```text
Audit this Rails app's RSpec suite for speed issues. Use direct execution and prefer test-prof profiling.
```

Example command style inside the audit:

```text
run the suite with the project's normal RSpec entrypoint
enable test-prof or related profiling hooks if they exist in this repo
profile a small set of representative specs before widening the search
```

The point of direct mode is to measure first, then decide whether the top wins are global bottlenecks, expensive files, or local setup patterns.
