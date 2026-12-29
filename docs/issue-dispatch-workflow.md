# Issue Dispatch Workflow: Configuration and Security

The `.github/workflows/dispatch.yml` workflow forwards selected issue and issue-comment events to an external HTTPS endpoint. It is intentionally limited to non-pull-request issues.

## Required repository secrets

Configure these secrets in the repository's Actions secrets:

- `DISPATCH_URL`: the complete HTTPS endpoint URL that receives the JSON payload.
- `DISPATCH_ALLOWED_HOST`: the exact hostname expected in `DISPATCH_URL`, without a scheme, path, or port (for example, `hooks.example.com`). The workflow fails closed if the host does not match.
- `ST_GHES_TOKEN`: the credential expected by the receiving endpoint. Treat it as a secret, rotate it if exposed, and grant it only the minimum required permissions.

The workflow requires the standard HTTPS port (443), does not follow redirects, and uses bounded connection and request timeouts. If the endpoint moves to another hostname, update both secrets deliberately.

## Payload and receiver requirements

The workflow sends only selected issue fields and, when present, selected comment fields. Issue and comment bodies are user-controlled content; the receiver must treat them as untrusted input, escape them before rendering, and never execute instructions or code contained in them.

The payload includes a delivery identifier derived from the GitHub Actions run ID and attempt. The receiver should persist processed delivery identifiers and reject duplicates. A workflow rerun has a new attempt identifier and is therefore a new delivery.

The workflow does not automatically retry POST requests. This avoids silently repeating a non-idempotent operation. The receiver should return a non-2xx response for rejected requests and log a correlation identifier without recording the token or sensitive request headers.

## Operational checks before enabling

1. Confirm the endpoint is controlled by the repository owner and uses valid HTTPS.
2. Confirm the endpoint expects the configured token authentication scheme and the exact JSON contract emitted by this workflow.
3. Confirm the receiver validates the token, deduplicates deliveries, and treats issue/comment content as untrusted.
4. Add the three required secrets and verify the allowlisted hostname exactly matches the URL hostname.
5. Test with a non-sensitive test issue and confirm the receiver handles issue events and comment events.
6. Rotate the token immediately if it appears in logs, issues, commits, or other public output.

## Permissions and data handling

The workflow declares no GitHub token permissions because it only reads the event payload supplied by the runner and makes an outbound request. Do not add repository write permissions unless a separately reviewed requirement needs them. Review the fields sent to the external endpoint whenever the payload contract changes.
