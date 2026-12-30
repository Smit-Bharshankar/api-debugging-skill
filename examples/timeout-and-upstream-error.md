# Timeout or upstream error

**Illustrative scenario.** No live request was made.

## User problem

“`GET /api/catalog` sometimes times out and sometimes returns 504.”

## Supplied evidence

The user reports intermittent client timeouts and sanitized 504 responses, but no timings, request IDs, or gateway/upstream logs.

## Investigation path

- Record client timeout and 504 as distinct observations; identify whether the client timed out before or after receiving response headers if known.
- Gather timestamps, elapsed time, request IDs, gateway headers, and corresponding upstream timing/logs.
- Compare gateway timeout settings with observed upstream duration.
- Avoid repeated polling or assuming that a timed-out request did no server work.

## Appropriate capability

Inspect existing client, gateway, and upstream telemetry. A health check can show current reachability but does not establish the cause of intermittent latency.

## Expected observations

A 504 indicates a gateway/proxy reported an upstream timeout. A client timeout indicates the client's deadline elapsed. Neither proves the upstream service is down; intermittent behavior requires correlated timing evidence.

## Finding and confidence

**Confirmed:** the user observed client timeouts and 504 responses. **Possible:** slow or unavailable upstream, gateway timeout mismatch, or network delay; the supplied evidence does not distinguish them.

## Safe recommendation

Correlate requests across gateway and upstream logs, then address the evidenced bottleneck or timeout configuration. Do not automatically retry state-changing requests; this example uses GET but endpoint side effects still need consideration.

## Verification status

**Not executed.** Verify through authorized, bounded observation of normal or controlled traffic and compare latency at each hop.
