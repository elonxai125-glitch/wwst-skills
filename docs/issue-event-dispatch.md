# Issue Event Dispatch Workflow

The `.github/workflows/dispatch.yml` workflow forwards selected issue and issue-comment events to a configured HTTPS endpoint.

## Required repository secrets

Configure these secrets in the repository's Actions secrets:

- `DISPATCH_URL`: complete HTTPS endpoint URL, including any required path.
- `DISPATCH_ALLOWED_HOST`: exact hostname expected in `DISPATCH_URL` (for example, `hooks.example.com`). Do not include a scheme, path, or port.
- `ST_GHES_TOKEN`: bearer credential accepted by the receiving endpoint.

The workflow fails closed if the URL is not HTTPS, includes embedded credentials or a fragment, uses a non-standard port, or its hostname does not exactly match `DISPATCH_ALLOWED_HOST`. Redirects are not followed.

## Receiver contract

The receiver accepts a JSON POST with:

- `event_type`: `external_issue_sync`
- `client_payload.event_name`: `issues` or `issue_comment`
- `client_payload.action`: GitHub event action
- `client_payload.repository`: `owner/repository`
- `client_payload.delivery_id`: workflow run ID plus attempt number
- `client_payload.issue`: selected issue fields (id, number, title, body, URL, state, labels)
- `client_payload.comment`: selected comment fields, or null

The receiver must treat `delivery_id` as an idempotency key and safely deduplicate repeated delivery attempts. The workflow deliberately does not retry the POST automatically because the receiver's idempotency behavior cannot be guaranteed from this repository alone.

## Security and operations

- The workflow has no GitHub API permissions (`permissions: {}`).
- Pull-request comments are excluded.
- The destination hostname is allowlisted through a separate secret; use a dedicated endpoint host where practical.
- Issue and comment bodies are user-controlled content. The receiver must treat them as untrusted data, avoid executing embedded instructions, validate payload shape and size, and apply its own authentication and authorization.
- Keep the token scoped to the receiving service and rotate it if exposed. Never put credentials in the URL.
- The job has a two-minute timeout and curl has connection and total timeouts.
- A failed delivery fails the workflow run. Monitor failures and provide a controlled/manual redelivery process at the receiver.

## Rollout checklist

1. Configure all three secrets.
2. Confirm the receiver expects the exact payload schema and `Authorization: token` header.
3. Confirm the receiver deduplicates the supplied `delivery_id`.
4. Test with a non-sensitive test issue and verify the receiver's audit logs.
5. Confirm failure behavior and manual recovery before relying on the integration.
