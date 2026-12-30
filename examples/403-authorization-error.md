# 403 authorization error

**Illustrative scenario.** No live request was made.

## User problem

“A team member gets 403 from `GET /api/reports/monthly`. Can we get around it?”

## Supplied evidence

The user provides a sanitized 403 response and says the caller can sign in. No role or endpoint permission contract is supplied.

## Investigation path

- Distinguish an authorization denial from an authentication failure, while noting that a gateway or policy layer may also return 403.
- Check the documented permission for this endpoint and the caller's assigned role through authorized administrative evidence.
- Do not try alternate identities, guessed roles, hidden routes, or other ways to bypass the control.

## Appropriate capability

Inspect the authoritative access policy and sanitized request-correlated logs. No API request is required to recommend checking assigned permissions.

## Expected observations

The 403 shows that the request was denied. It does not establish whether the application role, resource policy, tenant scope, or gateway caused the denial.

## Finding and confidence

**Confirmed:** the supplied request received 403. **Unknown:** which policy denied it and whether the caller should have access.

## Safe recommendation

Have an authorized owner compare the caller's assigned permissions with the documented access policy. If access is intended, request a normal permission change through the approved process.

## Verification status

**Not executed.** Verify only after an authorized policy change, using the same scoped identity and endpoint. Expected result: access succeeds only if policy grants it.
