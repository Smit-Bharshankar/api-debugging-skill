# 429 rate limit

**Illustrative scenario.** No live request was made.

## User problem

“Our dashboard gets 429 from `GET /api/usage`.”

## Supplied evidence

The sanitized response contains `Retry-After: 30`. The request frequency and quota policy are not known.

## Investigation path

- Record the 429 and the server-provided retry delay.
- Stop immediate retries and honor `Retry-After`.
- Inspect documented quotas and existing request-rate metrics; check whether callers share a credential or quota bucket.
- Avoid sending repeated calls to reproduce the limit.

## Appropriate capability

Use existing logs/metrics or inspect the captured response headers. A live call is unnecessary to respect the supplied retry instruction.

## Expected observations

The API or an intermediary applied a rate/quota limit and supplied a 30-second retry delay. The evidence does not establish whether the client, shared quota, or service policy is responsible for reaching the limit.

## Finding and confidence

**Confirmed:** the supplied response is 429 with `Retry-After: 30`. **Likely:** the current request pattern exceeded an applicable limit, but the quota bucket and cause need evidence.

## Safe recommendation

Honor the delay, reduce unnecessary polling, and use documented backoff and caching. Compare request metrics against the configured quota before proposing a limit change.

## Verification status

**Not executed.** Verify from normal traffic or a controlled, authorized test that requests respect the delay and recover without aggressive retries.
