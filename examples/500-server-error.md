# 500 server error with unknown root cause

**Illustrative scenario.** No live request was made.

## User problem

“`POST /api/invoices` returns 500. Is the database down?”

## Supplied evidence

Only the status and a generic response body are provided. There is no request ID, server trace, or dependency health evidence.

## Investigation path

- Record the 500 and generic response as observations.
- Do not infer a database problem from the status.
- Request a correlation ID and approximate time, and inspect matching server and dependency logs if available.
- Do not replay the POST without specific permission; invoice creation could have side effects even if the client saw an error.

## Appropriate capability

Use sanitized server logs, trace data, or source inspection. A health check may establish general service reachability but cannot identify this invoice request's cause.

## Expected observations

The API returned a server error to the client. The internal failing component and whether the operation partially completed are unknown.

## Finding and confidence

**Confirmed:** the supplied response has status 500. **Possible:** an application or dependency failure; no evidence selects a root cause.

## Safe recommendation

Correlate the request with server logs and inspect operation/idempotency state before any retry. Report the specific failing layer only when traces or other evidence support it.

## Verification status

**Not executed.** After a supported correction, verify with a non-production fixture or specifically authorized operation and check for duplicate side effects.
