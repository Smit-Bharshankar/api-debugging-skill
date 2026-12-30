# 401 authentication error

**Illustrative scenario.** No live request was made.

## User problem

“`GET /api/profile` started returning 401 after our deployment.”

## Supplied evidence

The user provides a sanitized response status and says the client uses a configured credential. No credential value, response challenge header, or server logs are supplied.

## Investigation path

- Treat 401 as an authentication observation, not proof of an expired token.
- Check the sanitized `WWW-Authenticate` details, client credential source/rotation timing, and request-correlated auth logs if available.
- Compare deployment configuration references without printing secret values.
- Do not ask the user to paste a token or repeatedly replay requests.

## Appropriate capability

Use local configuration inspection or existing logs if available. A read-only GET may be considered only after confirming the target and that the endpoint is safe to call. No call is needed to interpret the supplied status.

## Expected observations

The response shows that the request was not accepted as authenticated. It cannot distinguish missing, invalid, expired, misrouted, or incorrectly configured credentials on its own.

## Finding and confidence

**Confirmed:** the observed request received 401. **Possible:** a deployment-related credential configuration or rotation issue; evidence is not yet sufficient to call it the cause.

## Safe recommendation

Check the configured secret reference, rotation status, and auth logs through trusted tooling. Keep the value redacted. Correct configuration only through the approved deployment/secret-management process.

## Verification status

**Not executed.** After configuration is checked or corrected, verify with an authorized request and confirm a successful authenticated response without logging the credential.
