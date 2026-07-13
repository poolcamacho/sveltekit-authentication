# Review Workflow (expanded)

The fifteen steps from SKILL.md, with what to look at, what to look for, and which
reference to consult. Work in order, ground every finding in a real path, and
feed the results into the output format. A review that cannot see enough of the
code should say so rather than guess.

## 1. Determine versions

Read `package.json` and the lockfile for `@sveltejs/kit`, `svelte`, the adapter,
and any auth library or provider SDK. Pin them. Behavior of hooks, cookies, and
CSRF handling differs across SvelteKit versions, and library flows differ across
their versions. Record what you found for section 14 of the report.

## 2. Verify current docs

For the versions in use, confirm how the relevant APIs actually behave before
asserting anything: cookie flags and the `path` requirement, `handle` and
`event.locals`, server vs universal load, form actions, redirects, server-only
modules, `$env`, and the built-in CSRF check. Use
`references/official-sources.md`. If you cannot access docs at run time, note
that and avoid claiming current-year verification.

## 3. Map authentication flows

Enumerate every way a principal is established: password login, OAuth or OIDC
callback, magic link, passkey, API key, and session resume from a cookie. For
each, find the entry point (route, action, endpoint), the credential check, and
where the session is created. A flow you did not find is a flow you did not
review; list the ones you could not locate. See
`references/authentication-patterns.md`.

## 4. Map session or token lifecycle

Trace creation, storage, transport, rotation, expiry, refresh, and revocation.
Where is the session record created and stored? What identifier and entropy? What
cookie flags? Does the id rotate on login and password change? Is there
server-side revocation and a global-logout path? For token designs: lifetimes,
refresh handling, and verification. See
`references/session-token-lifecycle.md`.

## 5. Map authorization decisions

For each protected resource and action, find where "is this allowed?" is asked
and answered, and against what data. Note whether inputs are derived from the
session or trusted from the client, and whether checks are route-level,
service-level, or both. Build a short map of resource to enforcement point. See
`references/authorization-patterns.md`.

## 6. Review hooks and locals

Read `hooks.server.ts`. How is the cookie read, the session resolved, and
`event.locals` populated? Is anything trusted that should be verified? Is there
per-user state in module scope (a leak across requests)? Is the coarse gate, if
any, kept coarse and not the only check?

## 7. Review cookie and token handling

Inspect every `event.cookies.set` and the resulting `Set-Cookie`. Check flags,
scope, and lifetime. For tokens: are they signed and verified correctly, kept in
server-only env, and stored on the client in an `HttpOnly` cookie rather than
`localStorage`? See cookie flags and token storage in
`references/session-token-lifecycle.md`.

## 8. Review route and endpoint protection

Cover pages, layouts, `+server.ts`, and form actions. Confirm the authoritative
check is server-side and present on each mutating action and endpoint, not only
in a layout or the browser. Distinguish universal load (runs in the browser too)
from server load. Try calling protected endpoints and actions directly. See
"where to enforce" and "layouts are not a security boundary" in
`references/authorization-patterns.md`.

## 9. Review tenant isolation

For multi-tenant apps: where is the tenant resolved (server-side, early), is
membership verified, and does every query enforce the tenant scope? Look for
unscoped queries and tenant ids trusted from the client. Check for cross-tenant
isolation tests. See `examples/multi-tenant-saas.md`. For single-tenant apps,
record that this step does not apply.

## 10. Review password and recovery flows

Check the hashing algorithm and that parameters come from current OWASP guidance,
not invented values. Review reset and email-verification tokens: single-use,
short-lived, hashed, and invalidating sessions on reset. Review MFA enrollment,
verification, and recovery codes. See passwords and MFA in
`references/authentication-patterns.md` and reset in
`references/session-token-lifecycle.md`.

## 11. Review attack resistance

CSRF (scope and limits of the built-in check, plus `SameSite`), XSS implications
for token secrecy (output encoding, CSP, `{@html}` with untrusted input), open
redirects on login and callbacks, session fixation (rotation on login),
brute-force and rate limiting on login, reset, magic-link, MFA, and token
endpoints, and enumeration on login and reset. See
`references/session-token-lifecycle.md`.

## 12. Review logging and observability

Confirm security events are audited (logins, logout, password and role changes,
admin actions) and that no secrets are logged (passwords, session ids, tokens,
full cookies), including in error reporting. See audit logging in
`references/session-token-lifecycle.md`.

## 13. Prioritize vulnerabilities

Rank findings by severity and exploitability. Critical: auth bypass, account
takeover, cross-user or cross-tenant data access. High: privilege escalation
paths, weak session lifecycle, missing rotation or revocation. Medium and low:
hardening gaps. Use `references/security-checklist.md` severity guidance.

## 14. Provide remediations

For each finding, give a concrete fix tied to the path: the change, where it goes,
and why it closes the issue. Prefer fixes that centralize enforcement over
per-route patches.

## 15. Provide migration and test plans

Sequence the remediations so each step leaves the app working and deployable, and
note which force re-authentication (for example changing session format or
rotating signing keys). Provide a security test plan that encodes the fixes as
tests: bypass attempts, cross-user and cross-tenant access, CSRF, open redirect,
brute-force, and lifecycle assertions. See the test plan in
`references/security-checklist.md`.
