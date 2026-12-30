# API debugging report templates

Use the full template when multiple checks or uncertainties need to be recorded. Omit unknown or irrelevant fields rather than guessing.

## Full report

```text
API DEBUGGING REPORT

Issue
- Endpoint and method:
- Environment:
- Expected behavior:
- Actual behavior:

Investigation
- Checks performed:
- Tools/capabilities used:
- Relevant observations:

Findings
- Finding:
- Classification: Confirmed / Likely / Possible
- Evidence:
- Impact:

Recommended correction
- Smallest practical change:
- Reasoning:

Verification
- Test to run:
- Expected result:
- Execution status: Executed / Not executed

Limitations
- Missing evidence or checks:
- Remaining uncertainty:
```

## Short report

```text
Finding: [concise cause assessment] — [Confirmed / Likely / Possible]
Evidence: [sanitized observation and source]
Next step: [smallest practical correction or discriminating check]
Verification: [expected result] — [Executed / Not executed]
Limitations: [important missing evidence, if any]
```

Use **Confirmed** only when evidence directly supports the cause or a controlled reproduction distinguishes it from reasonable alternatives. Keep observed facts separate from explanations. Never include raw credentials or sensitive personal data.
