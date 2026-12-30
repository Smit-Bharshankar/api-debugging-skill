# HTTP 200 response-contract mismatch

**Illustrative scenario.** No live request was made.

## User problem

“`GET /api/customers/42` returns 200, but the UI says `createdAt` is missing.”

## Supplied evidence

The user provides a sanitized response that omits `createdAt`. No API schema or versioned contract is supplied.

## Investigation path

- Confirm the actual response shape and content type from supplied evidence.
- Find the authoritative contract for the endpoint and deployed version before calling the missing field a defect.
- If the contract requires `createdAt`, inspect the serialization and version path for the field.
- Do not invent a schema or send requests containing customer data without authorization and redaction.

## Appropriate capability

Use a response validator only with the authoritative schema. Compare a known-good response only after removing personal and secret values. Source inspection may reveal serialization behavior.

## Expected observations

The supplied response lacks `createdAt`. A 200 only shows the request was reported successful; it does not prove the response conforms to the UI's expected contract.

## Finding and confidence

**Confirmed:** the supplied body omits `createdAt`. **Unknown:** whether that violates the authoritative API contract or reflects a version mismatch.

## Safe recommendation

Compare the response with the contract for the deployed API version. If the contract requires the field, trace its source through serialization and add a focused correction; otherwise align the UI with the supported contract.

## Verification status

**Not executed.** Validate a sanitized response against the authoritative schema and verify the field and type expected by the client.
