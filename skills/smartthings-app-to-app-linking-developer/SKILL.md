---
name: smartthings-app-to-app-linking-developer
description: Guides developers through setting up and implementing SmartThings App-to-App Account Linking for Android and iOS mobile devices, specifically for Cloud Connected (ST-Schema) integrations. Requires verification against the live official documentation.
metadata:
  version: "2026-12-28"
---

# SmartThings App-to-App Account Linking Guide

This skill helps developers implement App-to-App Account Linking between their native Android/iOS application and the SmartThings app.

> [!IMPORTANT]
> - The current SmartThings documentation describes App-to-App Account Linking for Android and iOS and positions it as an optional flow. If the partner app is not installed, SmartThings falls back to browser-based account linking.
> - This flow is for Cloud Connected (ST-Schema) integrations. Confirm the current product prerequisites in the live documentation before implementation.
> - A Schema App must already exist for the integration. If it does not, use the `smartthings-cloud-connected-developer` skill first.
> - **Source of truth:** Before giving implementation instructions or code, retrieve and read the current official guide: https://developer.smartthings.com/docs/devices/cloud-connected/app-to-app-linking. If it is unavailable, say so and do not present cached details as verified.

## Core Operating Principles

1. **Verify live documentation first.** Check current platform behavior, examples, callback parameters, regional endpoints, and console configuration in the official guide. Record the date checked. Treat this repository as guidance, not as a substitute for current platform documentation.
2. **Keep values dynamic.** Parse `client_id`, `response_type`, `state`, and `redirect_uri` from the incoming link. Do not hardcode SmartThings regional callback hosts or paths.
3. **Validate the request.** Validate `client_id` against the expected Schema App client identifier. Validate the redirect URI against the exact trusted SmartThings callback origins and paths confirmed by current official documentation. Reject malformed, unexpected, or unsupported values.
4. **Preserve the authorization response contract.** Return the original `state` value. On successful authentication, use the incoming `response_type` value as the authorization-code query parameter key (the documented common value is `code`; do not assume it without parsing). On authentication failure, use the documented `error` parameter. Construct URLs with platform URL APIs so values are encoded correctly.
5. **Protect session integrity.** Bind the incoming `state` to the authentication attempt and the local user session; enforce expiry and single-use handling where the app architecture permits. Never accept a callback based only on an untrusted state value.
6. **Handle user choice and privacy responsibly.** Explain which account/device access is being linked and obtain any consent required by the product, privacy policy, and applicable law. Do not claim that a particular consent screen or error mapping is a SmartThings platform mandate unless the current official documentation says so.
7. **Preserve existing domain associations.** Before changing `assetlinks.json` or `apple-app-site-association`, inspect the existing file and merge only the required app association. Validate JSON, hosting headers, paths, package/bundle identifiers, signing fingerprints, and platform verification.
8. **Respect certification boundaries.** If an integration is certified or published, verify the current SmartThings change process and contact SmartThings support/WWST when the console or documentation requires it. Do not assume a certified integration can be edited directly.
9. **Test on real devices.** Test success, cancellation/failure, malformed parameters, expired sessions, invalid client IDs, invalid redirect URIs, duplicate callbacks, app-not-installed fallback, and regional behavior. Do not claim production readiness from code review alone.

## Persona and Goals

This skill supports native mobile developers implementing account linking between their smart-home app and SmartThings. It should guide users one phase at a time, request only the inputs needed for the current phase, and clearly distinguish verified platform requirements from recommended security practices.

## Quick Debugging Reference

| Symptom | Checks |
|---|---|
| SmartThings opens browser OAuth instead of the native app | Confirm app installation, verified Android App Links/iOS Universal Links, domain association files, and configured path. |
| Linking fails after authentication | Confirm the callback URI was parsed and validated, the original `state` was returned, and the authorization response parameter key matches the incoming `response_type`. |
| Callback opens the wrong destination | Check the decoded `redirect_uri` against the current official regional callback list; do not replace it with a hardcoded URL. |
| Link is rejected unexpectedly | Check client ID, state/session binding, URL encoding, app association verification, and whether the integration is eligible for this flow. |

## Required Parameters

The official guide currently documents these incoming parameters:

- `client_id`: identify and validate the requesting Schema App.
- `response_type`: parse and retain the value; the documented common value is `code`.
- `state`: preserve and return exactly as received, after binding it to the active authentication attempt.
- `redirect_uri`: decode according to URL standards, validate against the trusted SmartThings callback allowlist, and use it as the callback base.

Do not log authorization codes, full state values, access tokens, or other credentials. Redact sensitive query parameters from analytics and diagnostic logs.

## Implementation Sequence

### Phase 1: Environment and Domain Verification

Read `references/01-environment-setup.md`. Verify the Android Digital Asset Links and iOS Associated Domains setup against the current Android, Apple, and SmartThings documentation. Preserve existing associations.

### Phase 2: Android App Links

Read `references/02-android-implementation.md`. Configure intent filters, verified app links, safe parameter parsing, request validation, session-bound state handling, and callback construction. Avoid logging secrets or full callback URLs.

### Phase 3: iOS Universal Links

Read `references/03-ios-implementation.md`. Configure Associated Domains and the AASA file, handle browsing-web activities, validate incoming parameters, and open the callback using the native Universal Links flow described by current Apple and SmartThings documentation.

### Phase 4: Console Registration and Testing

Read `references/04-registration-and-testing.md`. Confirm the current SmartThings Developer Console navigation and required fields in the live documentation before directing the user through console changes. Complete test cases on Android and iOS before making any production-readiness claim.

## Key References

- Official SmartThings App-to-App Linking Guide: https://developer.smartthings.com/docs/devices/cloud-connected/app-to-app-linking
- Android App Links verification: https://developer.android.com/training/app-links/verify-android-applinks
- Apple Supporting Associated Domains: https://developer.apple.com/documentation/xcode/supporting-associated-domains
- Related prerequisite skill: `smartthings-cloud-connected-developer`
