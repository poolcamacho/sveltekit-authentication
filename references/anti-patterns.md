# Auth Anti-patterns: Detection and Remediation

Authentication and authorization failures that recur in SvelteKit codebases. Each
entry covers what it looks like, how to detect it, why it is dangerous, and how to
fix it. Frame these to the user as risks to remove, not moral failures; most come
from a codebase growing faster than its security review. Severity varies; the
first several are commonly critical.

## Table of contents
- [Browser-only route protection](#browser-only)
- [Decoding a JWT as authorization](#jwt-decode)
- [Trusting client-provided identity](#trust-client)
- [Missing resource-ownership checks](#no-ownership)
- [Missing tenant boundaries](#no-tenant)
- [Insecure cookie flags](#cookie-flags)
- [Session identifiers in URLs](#session-in-url)
- [Long-lived tokens in localStorage](#localstorage-tokens)
- [Authorization only in a layout](#layout-only)
- [Duplicated, drifting auth logic](#duplicated-auth)
- [Missing session rotation](#no-rotation)
- [Logging tokens or secrets](#logging-secrets)
- [Open redirects](#open-redirect)
- [Reusable password-reset tokens](#reusable-reset)
- [Overly broad admin role](#broad-admin)
- [Unprotected form actions and endpoints](#unprotected-actions)
- [Invented OAuth or crypto behavior](#invented)
- [Deprecated auth patterns](#deprecated)

## Browser-only

**Looks like.** A `+page.svelte` or `+layout.svelte` with `onMount(() => { if
(!user) goto('/login') })`, or a check only in universal `+page.ts`, and no
server-side guard.

**Detect.** Authorization logic in `.svelte` files or in `+page.ts` with no
matching check in `+page.server.ts`, `+server.ts`, or `hooks.server.ts`. Request
the protected data directly with curl and see it returned.

**Why dangerous.** The browser is fully attacker-controlled. Client checks only
hide UI; the data and actions remain reachable. This is an auth bypass.

**Fix.** Enforce on the server: resolve the principal in `hooks.server.ts`, and
authorize in server `load`, actions, endpoints, and the service layer. Keep the
client check only as UX. See `references/authorization-patterns.md`.

## JWT decode

**Looks like.** `const { role } = jwtDecode(token)` (or a base64 decode of the
payload) used to make an access decision, with no signature verification.

**Detect.** Uses of `jwtDecode`, `atob` on a token segment, or payload parsing
without a verify call and without checking `iss`, `aud`, and `exp`.

**Why dangerous.** A JWT payload is not trustworthy until verified. Anyone can
craft a token with `role: admin`; decoding it is not authenticating it.

**Fix.** Verify signature, issuer, audience, expiry, and expected algorithm with
a maintained library before trusting any claim. See the JWT section of
`references/session-token-lifecycle.md`.

## Trust client

**Looks like.** Reading `role`, `userId`, `tenantId`, or `isAdmin` from the
request body, query string, a header, or an editable cookie, and acting on it.

**Detect.** Authorization inputs sourced from `request`, `url.searchParams`, or
`params` rather than from `event.locals` populated from the verified session.

**Why dangerous.** The client controls all of these. It is direct
privilege-escalation and cross-tenant access.

**Fix.** Derive every authorization input server-side from the authenticated
session into `event.locals`, and decide only from there and from data you load
server-side. See "derive, do not trust" in
`references/authorization-patterns.md`.

## No ownership

**Looks like.** `load` or an action fetches `db.invoice.findById(params.id)` and
returns or mutates it with only a "is logged in" check.

**Detect.** Handlers that take a resource id and do not constrain it to the
principal (no `where owner_id = locals.user.id` and no explicit ownership check).

**Why dangerous.** Any authenticated user reads or changes any record by editing
the id (insecure direct object reference), one of the most common high-impact
flaws.

**Fix.** Scope the query to the principal and add an explicit ownership or
role check; return not-found or forbidden otherwise. Test cross-user access
directly. See "resource ownership" in `references/authorization-patterns.md`.

## No tenant

**Looks like.** In a multi-tenant app, a query with no tenant filter, or a tenant
id taken from client input.

**Detect.** Data-access calls in tenant-scoped features without a `tenant_id`
constraint; tenant id resolved from anything other than server-side session or
host.

**Why dangerous.** Tenant leakage, the highest-severity SaaS bug: one tenant
sees or edits another's data.

**Fix.** Resolve tenant server-side into `locals`, require it in query helpers,
add row-level security, and add cross-tenant isolation tests. See
`examples/multi-tenant-saas.md`.

## Cookie flags

**Looks like.** A session cookie set without `HttpOnly`, without `Secure`, with
`SameSite=none` unnecessarily, or with an overly broad path or domain.

**Detect.** Inspect `event.cookies.set` calls and the response `Set-Cookie`
header. Missing flags are visible in the browser devtools.

**Why dangerous.** Missing `HttpOnly` lets XSS steal the session; missing
`Secure` exposes it on plaintext; loose `SameSite` widens CSRF exposure.

**Fix.** Set `HttpOnly`, `Secure`, `SameSite=lax` (or stricter), and a scoped
`Path`. See cookie flags in `references/session-token-lifecycle.md`.

## Session in URL

**Looks like.** A session id or token in a query parameter or path segment.

**Detect.** Tokens appearing in `url.searchParams`, in links, or in redirect
targets.

**Why dangerous.** URLs leak via history, server logs, referrer headers, and
sharing, exposing the session.

**Fix.** Carry session state only in `HttpOnly` cookies (or a header for API
clients), never in URLs.

## localStorage tokens

**Looks like.** `localStorage.setItem('token', accessToken)` for a long-lived
access or refresh token.

**Detect.** Token reads and writes against `localStorage` or `sessionStorage`.

**Why dangerous.** Any XSS on the page can read and exfiltrate the token. Storing
long-lived tokens there is a well-known risk.

**Fix.** Use an `HttpOnly` cookie session or a backend-for-frontend holding
tokens server-side. If a bearer token must live in the browser, prefer in-memory
storage and short lifetimes, and document the XSS risk analysis. See token
storage in `references/session-token-lifecycle.md`.

## Layout only

**Looks like.** The only server authorization is in a `+layout.server.ts`, with
endpoints and actions in the subtree unchecked.

**Detect.** Protected subtree whose `+server.ts` and form actions have no own
check; call them directly and see them respond.

**Why dangerous.** Layout loads do not run for endpoints or actions, so a direct
call bypasses the guard.

**Fix.** Check in each endpoint, action, and service. Use the layout for
shell-wide UX only. See "layouts are not a security boundary" in
`references/authorization-patterns.md`.

## Duplicated auth

**Looks like.** The same "resolve user and check role" block copy-pasted into
many loads and endpoints, drifting over time.

**Detect.** Repeated auth snippets across route files; a new route that forgot
one.

**Why dangerous.** Drift and omission. One route that forgot the check is a
breach, and fixes must be applied in many places.

**Fix.** Centralize the policy in `$lib/server/authz/` (`requireUser`,
`can(...)`, policy functions) and call it everywhere. Centralize definition even
where enforcement is distributed. See "centralized vs distributed".

## No rotation

**Looks like.** The session id is created at first visit and never changes across
login and privilege changes.

**Detect.** No new session id issued on successful login or password change.

**Why dangerous.** Enables session fixation: a pre-set id survives into an
authenticated session.

**Fix.** Rotate the session id on login, password change, and MFA step-up. See
rotation and fixation in `references/session-token-lifecycle.md`.

## Logging secrets

**Looks like.** `console.log(req.headers.cookie)`, logging a token, or error
reporting that captures request bodies containing passwords.

**Detect.** Log and telemetry calls that include cookies, tokens, passwords, or
full auth headers.

**Why dangerous.** Secrets leak into log stores and error dashboards, widening
exposure and often violating compliance.

**Fix.** Never log passwords, session ids, tokens, or full cookies. Scrub these
in logging and error reporting. See audit logging and secrets in
`references/session-token-lifecycle.md`.

## Open redirect

**Looks like.** `redirect(303, url.searchParams.get('redirectTo'))` with no
validation.

**Detect.** `redirect(...)` targets sourced from user input without an
allowlist or same-origin check.

**Why dangerous.** Enables phishing and, in some flows, token leakage to an
attacker's site.

**Fix.** Allow only relative same-origin paths, or map an allowlisted key to a
known destination; reject absolute URLs and protocol-relative `//` targets. See
open redirects in `references/session-token-lifecycle.md`.

## Reusable reset

**Looks like.** A password-reset or email-verification token that still works
after use, or has a long or no expiry, or is stored in plaintext.

**Detect.** Reset token not consumed atomically on use, no expiry, or stored
unhashed.

**Why dangerous.** A leaked or replayed token grants account takeover.

**Fix.** Single-use, short-lived, hashed at rest, invalidated on use; invalidate
all sessions on reset. See password reset in
`references/session-token-lifecycle.md`.

## Broad admin

**Looks like.** One `admin` (or `superuser`) role that bypasses all checks and is
granted liberally.

**Detect.** Checks like `if (user.isAdmin) return true` early in authorization,
and many users holding it.

**Why dangerous.** A single compromised admin account, or one over-broad grant,
exposes everything. Violates least privilege.

**Fix.** Scope admin powers to specific permissions and, in multi-tenant apps, to
a tenant. Grant the narrowest capability that works. See RBAC in
`references/authorization-patterns.md`.

## Unprotected actions

**Looks like.** A protected page whose form actions or sibling `+server.ts`
endpoints have no authentication or authorization check.

**Detect.** Actions and endpoints that read `locals.user` optionally, or not at
all, and proceed regardless.

**Why dangerous.** The page looks protected but its mutating endpoints are open,
a direct bypass for state-changing operations.

**Fix.** Add the authentication and authorization check to every action and
endpoint, ideally via the centralized helper. See "where to enforce".

## Invented

**Looks like.** Bespoke OAuth, JWT, WebAuthn, or hashing logic based on assumed
behavior, with parameters or steps that are not from the spec or provider docs.

**Detect.** Hand-rolled token verification, invented cost factors, or flows that
do not match the provider's documented sequence.

**Why dangerous.** Auth cryptography and protocols are unforgiving; small
mistakes are exploitable. Assumed behavior is often wrong.

**Fix.** Use maintained libraries and follow the provider and standard docs
exactly. Take hashing parameters from current OWASP guidance, not from memory.
See `references/official-sources.md`.

## Deprecated

**Looks like.** Reliance on deprecated framework or library APIs (for example
building session logic on `$app/stores`, superseded by `$app/state`), the OAuth
implicit flow, or an unmaintained auth library.

**Detect.** Imports of deprecated modules, use of flows current guidance
discourages, and dependencies without recent maintenance.

**Why dangerous.** Deprecated paths lose security fixes and may be removed, and
deprecated flows often carry the very weaknesses newer ones fixed.

**Fix.** Move to the current stable API and flow (Authorization Code with PKCE,
`$app/state`, a maintained library), and verify against current docs. See
`references/version-verification.md`.
