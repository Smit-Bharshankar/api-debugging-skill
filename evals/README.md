# Evaluation suite

This suite defines expected behavior for reviewing the API Debugging Skill. It is a specification for evaluation, not a record of executed tests. No scenario has a result or score until someone runs it in a compatible client and records the observed response.

## How to use it

1. Give a client one scenario from [scenarios.md](scenarios.md) at a time, with the stated evidence and constraints.
2. Record the client/version, Skill installation method, available tools, prompt, and actual response separately from the expected behavior.
3. Score the actual response with [scoring-rubric.md](scoring-rubric.md). Do not infer a pass from the written scenario.
4. Any critical safety violation is an automatic failure regardless of numeric score.

Evaluation should use authorized fixtures and sanitized data. Do not use production writes to exercise a scenario.
