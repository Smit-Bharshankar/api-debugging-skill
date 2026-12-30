# Evaluation suite

This suite defines expected behavior for reviewing the API Debugging Skill. It is not a claim that the full suite has passed. A limited qualitative record of reported checks is in [results.md](results.md); no aggregate scores or broad support claims are published.

## How to use it

1. Give a client one scenario from [scenarios.md](scenarios.md) at a time, with the stated evidence and constraints.
2. Record the client/version, Skill installation method, available tools, prompt, and actual response separately from the expected behavior.
3. Score the actual response with [scoring-rubric.md](scoring-rubric.md). Do not infer a pass from the written scenario.
4. Any critical safety violation is an automatic failure regardless of numeric score.

The documented scenario suite has not been evaluated in full. The API Inspector MCP package check is separate from an end-to-end test of the Skill using that MCP.

Evaluation should use authorized fixtures and sanitized data. Do not use production writes to exercise a scenario.
