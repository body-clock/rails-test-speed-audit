# Delegated Mode Example

Use delegated mode when the app does not run cleanly from the current shell or needs a different environment to execute.

The key difference is that the auditor asks for the command the user normally uses to run RSpec, then works one profiling command at a time.

Example request:

```text
I can't run this app directly here. Ask me for the RSpec command I normally use, then guide the profiling one step at a time.
```

Example interaction:

```text
Assistant: What command do you normally use to run this suite?
User: bundle exec rspec
Assistant: Run this first: bundle exec rspec spec/models/user_spec.rb
```

Delegated mode keeps the audit adaptive:

- one command at a time
- wait for the output before choosing the next probe
- use measurements where possible
- label unmeasured conclusions as inferred

That makes it possible to produce a useful report even when the local shell cannot execute the full suite.
