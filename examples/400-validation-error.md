# 400/422 request validation failure

**Illustrative scenario.** No live request was made.

## User problem

“`POST /api/orders` is returning 422. What is wrong?”

## Supplied evidence

The user provides a sanitized response:

```json
{
  "error": "validation_failed",
  "fields": { "quantity": "must be a positive integer" }
}
```

No request body or authoritative endpoint schema is available.

## Investigation path

- Record the 422 and the field-level message as observations.
- Ask for a sanitized request body and the documented request contract if needed to determine whether the submitted value or the server's validation is wrong.
- Do not send another POST without specific permission; it could create an order if validation behavior changes or differs by environment.

## Appropriate capability

Inspect supplied evidence and the repository's route/schema if available. A response validator is appropriate only when an authoritative request or response schema is provided. No MCP call is necessary for the supplied evidence.

## Expected observations

The response indicates the server rejected `quantity` under its validation rule. It does not show what value the client sent or establish that the rule is incorrect.

## Finding and confidence

**Confirmed:** the response reports a validation failure for `quantity`. **Unknown:** whether the request value violated the intended contract or the validator is defective.

## Safe recommendation

Compare the sanitized submitted value with the documented contract. Correct the client payload if it violates the contract; otherwise inspect the relevant validation implementation and request-correlated logs.

## Verification status

**Not executed.** No request or correction was tested. Verify with a safe test fixture or specifically authorized controlled request and expect a valid positive integer to pass the relevant validation.
