# Debugging workflow

Use this reference when the issue needs more than a quick diagnosis. Record observations separately from interpretations.

## Symptom intake

Collect what is already available; do not make the user repeat it.

- Method and endpoint path (omit or redact sensitive query values).
- Environment and authorized scope.
- Expected result and actual status, body, relevant headers, and timing.
- Sanitized request and response examples, if available.
- Whether the result is consistent or intermittent.
- Approximate occurrence time and correlation/request ID.
- Relevant code, configuration, or deployment changes.

Ask a focused question only when the missing detail changes the safe next step or prevents a useful diagnosis.

## Failure-layer map

| Layer | Evidence to inspect |
|---|---|
| DNS, connection, TLS | Resolver/connection error, certificate details, network path, client and server timestamps |
| Timeout or latency | Which timeout expired, elapsed time, server timing/logs, upstream timing |
| Route or method | Configured base URL, path, method, route registration, proxy rewrite |
| Authentication | Credential presence/expiry/configuration without revealing its value; 401 details |
| Authorization | Authenticated identity/role and documented permission; 403 details |
| Rate limit | 429 response, rate-limit headers, `Retry-After`, request volume |
| Parsing or validation | Content-Type, sanitized payload shape, field-level error, schema |
| Business rule or conflict | Resource state, documented transition/rule, 409 or domain error |
| Application exception | Server logs/trace for the matching request ID and time |
| Database or dependency | Dependency health, error/latency evidence, correlated server trace |
| Gateway or upstream | Gateway response/headers, upstream status and timing, service logs |
| Response contract | Authoritative schema/version and observed response types/fields |
| Environment drift | Deployment/config versions, base URL, feature flags, dependency versions |

These are investigation areas, not conclusions. Multiple layers can contribute.

## Hypothesis and test table

For each plausible explanation, write a compact table before testing:

| Hypothesis | Evidence for | Evidence against or missing | Lowest-risk useful check | Result |
|---|---|---|---|---|
| Example: configured base path differs from route | Request returns 404; configured URL not yet checked | Route map unavailable | Compare the configured URL with documented route | Pending |

Choose checks that distinguish hypotheses. Change one variable at a time. Prefer existing logs, source, and sanitized captured responses before making network calls.

## Evidence and confidence

- **Observed:** directly present in a response, log, source, or executed check. Quote only the minimum and redact sensitive values.
- **Confirmed:** a cause is directly supported by authoritative evidence or a controlled reproduction that distinguishes it from reasonable alternatives. A matching server trace or a successful isolated correction check can qualify.
- **Likely:** the best-supported explanation, but a key confirming check is missing or alternatives remain.
- **Possible:** plausible, with limited supporting evidence. State what evidence would discriminate it.

A status code or common pattern alone does not confirm the internal cause. An unexecuted command is a proposed check, not evidence of its result.

## Verification

1. State the expected behavior and the smallest change/check that should produce it.
2. Keep the target and operation within the authorized scope.
3. For a mutation, require specific permission and avoid duplicate effects.
4. Compare the observed result to the expected result, including relevant contract and timing details.
5. Report whether the check was executed, its sanitized observation, and what remains unknown.
