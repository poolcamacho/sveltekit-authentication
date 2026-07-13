# Security Checklist and Test Plan

A checklist for reviewing SvelteKit auth, followed by a security test plan that
turns the checks into executable tests. Each item has a detection cue. Treat this
as a floor, not a certification: passing every item reduces risk but does not make
a system "completely secure". Calibrate to the app's threat model.

## Severity guidance

- Critical: authentication bypass, account takeover, cross-user or cross-tenant
  data access, secrets in the client bundle.
- High: privilege escalation, unverified tokens trusted as authorization, no
  session revocation where it is needed, missing rotation on login.
- Medium: weak cookie flags, missing rate limiting, enumeration, open redirect
  with limited impact, missing audit logging.
- Low: hardening and defense-in-depth gaps that need a chained condition to
  exploit.

## Authentication

- [ ] Every authentication flow (password, OAuth/OIDC, magic link, passkey, API
  key, session resume) is identified and establishes the session server-side.
- [ ] Passwords are hashed with an argon2 or bcrypt family algorithm using
  current OWASP parameters; no fast general-purpose hash; no plaintext stored,
  logged, or emailed.
- [ ] OAuth uses Authorization Code with PKCE, validates `state` and (for OIDC)
  `nonce`, and fully validates the ID token (signature, `iss`, `aud`, `exp`).
- [ ] Client secrets and signing keys are in server-only env, never `PUBLIC_`.
- [ ] JWTs, if used, are verified (signature, `iss`, `aud`, `exp`, expected
  algorithm) on every request; decoding alone is never treated as authentication.
- [ ] Magic-link and reset tokens are single-use, short-lived, and hashed at
  rest.
- [ ] Passkey ceremonies use a maintained WebAuthn library and verify challenge,
  origin, and relying-party id server-side; recovery is designed.
- [ ] MFA (where present) has single-use, hashed recovery codes and rotates the
  session on step-up.

## Session and token lifecycle

- [ ] Session identifiers come from a CSPRNG, have sufficient entropy, and carry
  no meaning; the store holds a hash of the id.
- [ ] Session cookie is `HttpOnly`, `Secure`, `SameSite` (lax or stricter), and
  `Path`-scoped, with a sensible lifetime and idle timeout.
- [ ] Session id rotates on login, password change, and MFA step-up.
- [ ] Server-side revocation exists; logout invalidates the session server-side,
  not just the cookie; global logout is available and fires on reset.
- [ ] No session identifier or token appears in a URL.
- [ ] Browser tokens live in `HttpOnly` cookies, not `localStorage`, or are held
  server-side by a backend-for-frontend.

## Authorization

- [ ] All authorization inputs (user id, roles, tenant, membership) are derived
  server-side from the verified session, never trusted from client input.
- [ ] The authoritative check is server-side and present on pages, layouts,
  endpoints, and every form action; not browser-only and not layout-only.
- [ ] Resource-ownership checks exist wherever a handler takes a resource id;
  cross-user access is denied and tested.
- [ ] Multi-tenant queries enforce tenant scope by default; tenant resolved
  server-side; cross-tenant isolation is tested; row-level security where
  available.
- [ ] Policy is centralized (one authz module) even if enforcement is
  distributed; deny by default.
- [ ] Admin powers are scoped to specific permissions, not one all-bypassing
  role.

## Attack resistance

- [ ] CSRF is addressed: the built-in origin check is understood and supplemented
  for custom or cross-origin endpoints; state changes are not on `GET`.
- [ ] XSS surface for token secrecy is minimized: output encoding, a content
  security policy, no `{@html}` with untrusted input.
- [ ] Redirects after login and on OAuth callbacks are restricted to
  allowlisted, same-origin targets; no open redirect.
- [ ] Login, reset, magic-link, MFA, and token endpoints are rate-limited across
  instances; enumeration is mitigated with uniform responses and timing.

## Observability and secrets

- [ ] Security events are audited with enough context to investigate.
- [ ] No passwords, session ids, tokens, or full cookies are logged, including in
  error reporting.
- [ ] Secrets are in a managed store, rotatable, and support overlapping keys
  during rotation.

## Security test plan

Turn the checks into tests. Automate what you can (Vitest for units and Playwright
for end-to-end), and keep the manual probes as a documented runbook.

**Authentication and bypass**
- Request each protected page, endpoint, and form action with no session and
  assert rejection (not just a client redirect). Repeat with a forged or expired
  cookie.
- Attempt login with wrong credentials and assert a generic error, comparable
  timing, and no account existence disclosure.
- For OAuth: tamper with `state` and assert the callback rejects it; supply an ID
  token with a wrong `aud` or expired `exp` and assert rejection.

**Authorization and ownership**
- As user A, attempt to read and mutate user B's resource by id; assert
  not-found or forbidden.
- As a low-privilege user, attempt an admin-only action directly against its
  endpoint and action; assert denial.
- Send a request with `role`, `userId`, or `tenantId` in the body or query and
  assert it has no effect on the decision.

**Tenant isolation (multi-tenant)**
- As a member of tenant A, attempt to access tenant B's resources through every
  entry point; assert denial. Include list endpoints, which must not leak B's
  rows.

**Session lifecycle**
- Capture the session id before and after login; assert it changed (rotation).
- Log out and reuse the old cookie; assert it is rejected (server-side
  revocation).
- Trigger global logout or password reset and assert all prior sessions are
  invalid.

**CSRF and redirects**
- Submit a cross-origin form to a state-changing action and assert rejection.
- Pass an absolute or protocol-relative URL as the post-login redirect target and
  assert it is not followed.

**Brute-force and rate limiting**
- Drive repeated failed logins and reset requests and assert throttling or
  lockout that does not enable a denial-of-service against a victim.

**Secrets and logging**
- Inspect the client bundle for any private env value or token; assert none are
  present.
- Trigger errors on auth paths and inspect logs; assert no passwords, tokens,
  session ids, or full cookies are recorded.
