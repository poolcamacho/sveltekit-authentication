# Session and Token Lifecycle

The credential a browser carries is the highest-value asset in an auth system.
This file covers its full lifecycle: how the identifier is formed, how the cookie
is flagged, how state rotates and is revoked, how fixation is defeated, where
tokens may and may not be stored on the client, and how logout works. Verify
current cookie behavior and defaults in the SvelteKit docs, since flag handling
and requirements change across versions.

## Table of contents
- [Session identifiers](#identifiers)
- [Cookie flags](#cookie-flags)
- [Session rotation](#rotation)
- [Session fixation](#fixation)
- [Session revocation and expiry](#revocation)
- [Token storage and browser-storage risks](#token-storage)
- [JWT handling](#jwt-handling)
- [Logout and global logout](#logout)
- [Password reset and email verification](#reset)
- [Brute-force and rate limiting](#brute-force)
- [CSRF](#csrf)
- [Open redirects](#open-redirects)
- [Audit logging](#audit)
- [Secret management](#secrets)

## Identifiers

A session identifier must be unpredictable and long enough that guessing is
infeasible. Generate it from a cryptographically secure random source (for
example the platform crypto API), not from `Math.random`, a timestamp, or a
sequential id. Do not encode meaning into it. Store a hash of the identifier in
the session store rather than the raw value, so that read access to the store
does not hand an attacker usable session tokens; compare by hashing the presented
id. Never place a session identifier in a URL, because URLs leak through history,
logs, referrer headers, and shared links.

## Cookie flags

Set the session cookie with, at minimum:

- `HttpOnly`: JavaScript cannot read it, mitigating token theft via XSS.
- `Secure`: sent only over HTTPS, so it is not exposed on plaintext connections.
- `SameSite`: `lax` is a reasonable default that mitigates CSRF for top-level
  navigations while allowing normal links; `strict` is tighter but breaks some
  cross-site entry flows; `none` requires `Secure` and is only for deliberate
  cross-site use.
- `Path`: scope to where the cookie is needed. SvelteKit requires a `path` when
  setting a cookie via `event.cookies.set`.
- A sensible `Max-Age` or `Expires` aligned to the session lifetime, plus an idle
  timeout enforced server-side.

Consider a host-only cookie and, for defense in depth, a cookie name prefix such
as `__Host-` (which enforces `Secure`, a host-only scope, and `Path=/`) where it
fits your deployment. Verify prefix and flag support against current docs and
your platform.

## Rotation

Rotate the session identifier (issue a new id, invalidate the old) at every
privilege change: on successful login, on password change, and on MFA step-up.
Rotation on login is the primary defense against session fixation. Rotating
periodically for long-lived sessions further limits the value of a stolen id.
With server-side sessions, rotation is cheap: create a new record (or new id for
the record) and overwrite the cookie.

## Fixation

Session fixation is when an attacker sets or learns a victim's session id before
login and reuses it afterward. Defeat it by never trusting a client-supplied
session id to become an authenticated session, and by rotating the id on
authentication so any pre-login id is discarded. Do not accept session ids from
URLs or request bodies.

## Revocation

Revocation is the ability to end a session before its natural expiry. Server-side
sessions revoke by deleting or flagging the store record; the next request fails
to resolve and is unauthenticated. Provide revocation for: user-initiated logout,
"log out everywhere", password change or reset (invalidate all sessions),
suspected compromise, and administrative action. Stateless JWTs cannot be revoked
by signature alone; if you use them and need revocation, add a server-side
denylist or keep access tokens short and revoke at the refresh step. Enforce both
an absolute session lifetime and an idle timeout.

## Token storage

Where a client keeps a token determines its exposure:

- `HttpOnly` cookie: unreadable by JavaScript, so XSS cannot exfiltrate it
  directly. The usual choice for a browser talking to its own server. Pair with
  CSRF defenses because cookies are sent automatically.
- `localStorage` / `sessionStorage`: readable by any script on the page, so any
  XSS can steal the token. Storing long-lived access or refresh tokens there is a
  well-known risk; do not do it without an explicit, documented XSS risk
  analysis and strong reasons. In-memory-only storage is better than `localStorage`
  for SPA access tokens because it does not survive a page reload for an attacker
  to scrape, but it is still exposed to XSS while the page runs.
- Bearer token in an `Authorization` header: suits machine-to-machine and
  separate clients; the storage question then moves to how that client holds the
  token.

For a SvelteKit app serving a browser, prefer the `HttpOnly` cookie session (or a
backend-for-frontend holding tokens server-side, see
`examples/separate-backend-api.md`). XSS remains the root risk to token secrecy;
reducing XSS (output encoding, a content security policy, avoiding
`{@html}` with untrusted input) protects tokens regardless of storage.

## JWT handling

If you use JWTs, verify on every request: the signature against the correct key,
the issuer (`iss`), the audience (`aud`), the expiry (`exp`), and, for OIDC ID
tokens, the `nonce`. Reject tokens with an unexpected algorithm (guard against
algorithm-confusion attacks by pinning expected algorithms). Keep signing keys in
server-only env (`$env/static/private` or `$env/dynamic/private`) and support key
rotation. Keep access-token lifetimes short and rely on refresh for longevity.
Do not put secrets in the payload; it is readable. Use a maintained JWT library;
do not hand-roll verification.

## Logout

Logout must end the session server-side, not merely clear the cookie in the
browser. Delete or invalidate the session record and clear the cookie with the
same attributes used to set it. "Log out everywhere" (global logout) invalidates
every session for the user; implement it by deleting all the user's session
records or by bumping a per-user token version that all sessions carry. Trigger
global logout automatically on password reset and on credential compromise.

## Reset

Password reset and email verification use single-use, short-lived, high-entropy
tokens, stored hashed, and invalidated on use or expiry. Rules:

- One-time use: consume the token atomically so it cannot be replayed. Reusable
  reset tokens are a common, serious flaw.
- Short expiry, appropriate to the flow.
- Do not reveal whether an email exists; return the same response whether or not
  an account matches, to reduce enumeration.
- On successful reset, invalidate all existing sessions and require re-login.
- Rate-limit issuance to prevent inbox flooding and enumeration.
- Deliver over email only; treat the token as a password-equivalent secret in
  logs and storage. Email verification tokens follow the same handling.

## Brute-force

Slow and cap credential-guessing. Rate-limit login attempts per account and per
source, add progressive delays or lockouts with care (avoid a denial-of-service
where an attacker locks out victims), and consider a CAPTCHA or proof-of-work
only as a later layer. Apply the same limits to password reset, magic-link
issuance, MFA verification, and token endpoints. Combine with breached-password
screening and MFA, which reduce the value of a guessed password. Implement limits
in `hooks.server.ts` or the action, backed by a shared store so limits hold
across instances.

## CSRF

Cross-site request forgery tricks a logged-in browser into making a state-changing
request using its cookies. SvelteKit includes built-in CSRF protection that
checks the `origin` header on form submissions (`POST`, `PUT`, `PATCH`, `DELETE`
with certain content types). Understand its exact scope in the current docs
before relying on it, and know its limits: cross-origin JSON APIs, custom fetch
flows, and non-browser clients may need additional handling. Defense in depth:
`SameSite` cookies, origin or double-submit checks for custom endpoints, and not
performing state changes on `GET`. Docs:
https://svelte.dev/docs/kit/configuration#csrf

## Open redirects

An open redirect sends the user to an attacker-controlled URL, often after login
via a `redirectTo` or `next` parameter, enabling phishing and, in some flows,
token leakage. Never redirect to a raw user-supplied URL. Allow only relative,
same-origin paths (reject anything starting with `//`, a scheme, or a different
host), or map an allowlisted key to a known destination. Validate before calling
`redirect(...)`. This is especially important on OAuth callbacks and post-login
navigation.

## Audit

Record security-relevant events: logins (success and failure), logout, password
change and reset, MFA enrollment and use, role and permission changes, and
administrative actions, with enough context (who, what, when, from where) to
investigate. Do not log secrets: never log passwords, session identifiers, tokens
(access, refresh, reset, or JWTs), or full cookie values. Scrub these from error
reporting and request logs. Audit logs support detection and incident response
and are often a compliance requirement.

## Secrets

Keep signing keys, client secrets, database credentials, and API keys in
server-only environment access (`$env/static/private`, `$env/dynamic/private`),
never in `PUBLIC_`-prefixed variables and never in the client bundle. Anything
with the `PUBLIC_` prefix is shipped to the browser by design. Rotate secrets
periodically and on suspected exposure, support more than one active key during
rotation, and store production secrets in a managed secret store rather than in
the repository or a committed `.env`. Docs:
https://svelte.dev/docs/kit/server-only-modules
