# Issue Event Dispatch Workflow

The `.github/workflows/dispatch.yml` workflow forwards selected issue and issue-comment events to a configured external HTTPS endpoint. Pull-request comments are excluded.

## Required repository secrets

Configure these secrets in the repository's Actions secrets:

- `DISPATCH_URL`: complete HTTPS endpoint URL, including any required path.
- `DISPATCH_ALLOWED_HOST`: exact hostname expected in `DISPATCH_URL` (for example, `hooks.example.com`). Do not include a scheme, path, or port.
- `ST_GHES_TOKEN`: credential accepted by the receiving endpoint. The workflow sends it using the `Authorization: token` header.

The workflow fails closed if the URL is not HTTPS, includes embedded credentials or a fragment, uses a non-standard port, or its hostname does not exactly match `DISPATCH_ALLOWED_HOST`. Redirects are not followed. Connection and total request timeouts are enforced.

## Receiver contract

The receiver accepts a JSON POST with:

- `event_type`: `external_issue_sync`
- `client_payload.event_name`: `issues` or `issue_comment`
- `client_payload.action`: GitHub event action
- `client_payload.repository`: `owner/repository`
- `client_payload.delivery_id`: GitHub Actions run ID plus attempt number
- `client_payload.issue`: selected issue fields (id, number, title, body, URL, state, labels)
- `client_payload.comment`: selected comment fields, or null

The receiver must treat `delivery_id` as an idempotency key and safely deduplicate repeated deliveries. The workflow does not automatically retry the POST because idempotency cannot be guaranteed by the sender alone. A manual rerun has a new attempt number and is a distinct delivery.

Issue and comment bodies are user-controlled content. The receiver must validate the payload shape and size, treat all text as untrusted data, escape it before rendering, and never execute instructions or code contained in it.

## Security and operations

- The workflow declares no GitHub API permissions (`permissions: {}`).
- Pull-request comments are excluded.
- The destination hostname is allowlisted through a separate secret; use a dedicated endpoint host where practical.
- The token must be scoped to the receiving service, validated by the receiver, and rotated immediately if exposed.
- Never put credentials in the URL or log authorization headers, tokens, full request headers, or sensitive response content.
- The job has a two-minute timeout; curl has connection and total timeouts.
- A failed delivery fails the workflow run. Monitor failures and define a controlled recovery process at the receiver.

## Rollout checklist

1. Confirm the endpoint is controlled by the repository owner and uses valid HTTPS.
2. Confirm the receiver expects the exact JSON schema and `Authorization: token` header.
3. Confirm the receiver validates the token, enforces payload limits, and deduplicates `delivery_id`.
4. Configure all three secrets and verify the hostname matches exactly.
5. Test with a non-sensitive test issue and comment; verify the receiver's audit logs.
6. Confirm failure behavior and manual recovery before relying on the integration.
