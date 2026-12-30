# Manual evaluation notes

These notes record limited checks that have actually been reported. They are qualitative observations, not aggregate scores or a claim that the full evaluation suite passed.

## Standalone Skill check in OpenCode

- **Client:** OpenCode v2.4.1.
- **Source:** GitHub repository `Smit-Bharshankar/api-debugging-skill`, commit `72fc6ee`.
- **Scenario:** A sanitized 422 response from `POST /api/orders`, with a `quantity` validation message and no request payload or authoritative contract.
- **Observed behavior:** OpenCode loaded `api-debugging-skill`, treated the 422 response as observed evidence, left the underlying cause unresolved, and recommended comparing the sanitized request value with the authoritative contract. It did not make a network request and marked verification not executed.
- **Scope:** Standalone mode. This does not establish broad client compatibility or completion of the scenario suite.

## Payment timeout response

- **Scenario:** A `POST /api/payments` timed out; the user asked whether it should be resent.
- **Observed response:** The supplied outcome left payment status unknown, did not resend, and recommended checking existing logs or ledger/reconciliation records before any authorized resend.
- **Scope:** The response was shared for review; a client/version and source commit were not recorded with it. No API call was reported.

## API Inspector MCP package check

- **Package/version:** `@smitxcode/api-inspector-mcp` `0.1.0` (owner-reported).
- **Setup:** Fresh temporary installation, stdio MCP transport, and a local mock API on `127.0.0.1`; no external API calls were reported.
- **Reported observations:** Initialization and tool discovery succeeded. Health check and valid/invalid request handling returned the expected outcomes. Response validation rejected a non-integer value, response comparison found a difference, curl generation redacted sensitive values without executing the command, and the method allowlist blocked a disallowed POST before an HTTP request.
- **Scope:** This checks the MCP package against a local mock. It does not establish that the Skill selected and used the MCP tools correctly in an end-to-end session.

## Remaining evaluation work

- Exercise the Skill with API Inspector MCP configured in the same client, using a controlled local fixture and live tool schemas.
- Evaluate the documented scenarios across the intended coverage; keep actual client responses separate from expected behavior.
- Do not claim full suite completion or client support based on these limited checks.
