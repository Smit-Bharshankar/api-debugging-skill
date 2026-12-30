# HTTP status and transport guide

Statuses are clues about the response path, not proof of an internal root cause. Check the actual response, relevant headers, request context, and correlated server evidence.

| Result | What it can indicate | What it does not prove | Useful next evidence |
|---|---|---|---|
| 400 | Malformed request or rejected input | Which field or component is wrong | Sanitized body, parser/validation message, Content-Type |
| 401 | Missing, invalid, or expired authentication | That the account lacks permission | Credential configuration/expiry and `WWW-Authenticate`; never expose credential values |
| 403 | Authenticated caller is not permitted, or access is denied by policy | That the route or resource does not exist | Documented permissions, identity/role, policy or gateway evidence |
| 404 | Unknown route/resource, wrong base path, hidden resource, or proxy mismatch | That the resource is definitely absent | Method, configured base URL, route map, proxy rewrite, resource state |
| 405 | Method not accepted for the route | That the path itself is wrong | `Allow` header and authoritative route contract |
| 408 | Request timed out at some HTTP component | Which component timed out or whether processing completed | Client/gateway/server timing and request ID |
| 409 | State conflict or domain rule conflict | The exact conflicting state | Sanitized error body and current state, using read-only inspection where possible |
| 413 | Request body exceeds a limit | Which layer enforces the limit | Body size and proxy/server limits |
| 415 | Unsupported request media type | That the payload fields are invalid | `Content-Type`, endpoint contract, parser configuration |
| 422 | Syntactically readable input rejected semantically | Which validation rule failed without details | Field-level error, authoritative schema, sanitized payload |
| 429 | Rate or quota limit reached | The exact reset time unless provided | `Retry-After`, rate-limit headers, request volume; do not retry aggressively |
| 500 | Server encountered an error | Database failure or any specific internal cause | Matching server trace/logs and dependency evidence |
| 502 | Gateway/proxy received an invalid upstream response | That the upstream service is down | Gateway/upstream logs, status, timing, connection details |
| 503 | Service temporarily unavailable or overloaded | A particular outage cause | Health/deployment state, capacity, `Retry-After`, dependency status |
| 504 | Gateway/upstream response exceeded a timeout | Whether the upstream completed work later | Timeout configuration and correlated gateway/upstream timing |

## Transport failures

- **DNS resolution failure:** check the exact configured hostname, resolver result, and environment-specific DNS configuration.
- **TLS/certificate failure:** inspect hostname, certificate chain/expiry, trust configuration, and system time. Do not disable verification as a diagnostic shortcut.
- **Connection refused:** the target host was reached but no service accepted the connection, or a network control refused it. Check target/port and service/listener evidence.
- **Connection reset:** a peer or intermediary closed an established connection. Correlate client, proxy, and server logs; do not infer which component without evidence.
- **Client timeout:** identify whether the deadline expired while connecting, waiting for headers, or reading the body. Do not assume the server did no work; avoid replaying a non-idempotent request.

## General investigation sequence

1. Confirm the target environment, method, path, and whether the client reached the intended host.
2. Preserve a sanitized response and relevant headers; record elapsed time and request ID.
3. Compare the request with the documented route and request contract.
4. Inspect correlated server or gateway evidence where available.
5. Test one hypothesis with the lowest-risk check. Do not turn a status-code pattern into a confirmed cause without discriminating evidence.
