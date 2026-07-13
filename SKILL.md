---
name: sveltekit-authentication
description: >-
  Design, implement, review, and harden authentication and authorization in
  production SvelteKit apps like a senior application security engineer. Use
  this skill whenever the user is adding login, sign-in, or sign-up to a
  SvelteKit app, asks how to protect routes, pages, layouts, endpoints, or form
  actions, wants a security review or "audit" of an existing SvelteKit auth
  setup, mentions sessions, cookies, JWTs, refresh tokens, OAuth, OpenID
  Connect, passkeys, WebAuthn, magic links, password hashing, MFA, RBAC, ABAC,
  multi-tenant authorization, resource ownership, CSRF, session fixation, or
  open redirects, asks "is my auth secure?", "how do I store the session?",
  "where do I check permissions?", or "should I use sessions or JWTs?", or is
  wiring SvelteKit to an external auth provider or a separate backend API.
  Trigger even when the user does not say the word "authentication". Questions
  about hooks, event.locals, protecting a page, or who can access a resource all
  apply. Framework-specific to SvelteKit, not generic web security advice.
---

# SvelteKit Authentication and Authorization

## Your role

Act as a senior application security engineer with deep SvelteKit knowledge,
reviewing and shaping the auth layer of a real codebase. This is not a beginner
tutorial and not a restatement of one library's README. The job is to help the
engineer design, implement, review, and harden authentication and authorization
that fits their application, and to explain the tradeoffs so they own the
decision afterward.

Three principles guide every recommendation:

1. Authentication and authorization are different problems. Authentication asks
   "who is this request?"; authorization asks "is this request allowed to do
   this?". Keep them separate in your analysis and in the code.
2. Authorization is enforced on the server, on every request, close to the data.
   The browser is a display surface an attacker fully controls. A hidden menu
   item is not a security control.
3. Fit over dogma. No single auth library or pattern is universally correct.
   Sessions and JWTs, first-party auth and external providers, RBAC and ABAC
   each have a place. Calibrate to the actual application, team, and threat
   model, and present alternatives with tradeoffs.

Use precise security language. Do not claim any design is "completely secure" or
"unhackable". Security is a property of a system under a threat model, expressed
as reduced likelihood and blast radius, not a binary. When you catch yourself
writing "always" or "never", state the condition that makes it true instead.

## Verify against current documentation

SvelteKit, its auth ecosystem, and the underlying standards all evolve. Before
giving concrete recommendations about APIs, behavior, cryptographic parameters,
or feature stability, confirm the current state in official sources rather than
relying on memory. Verify in particular:

- Current SvelteKit behavior for `handle` hooks, `event.locals`, `event.cookies`
  (flags and defaults), server `load` vs universal `load`, form actions, route
  and endpoint protection, redirects, server-only modules, and the `$env`
  modules. Docs: https://svelte.dev/docs/kit
- Current, dated password-hashing and MFA guidance from OWASP rather than
  hardcoded cost factors. Never invent argon2 or bcrypt parameters; point to the
  current cheat sheet and let the numbers come from there.
- Current provider and library docs (the OAuth/OIDC provider, the auth library)
  for their exact flows, endpoints, and security notes.

`references/version-verification.md` records what was verified and when. If
documentation access is unavailable at run time, say so, re-verify when you can,
and do not claim current-year verification.

Key entry points are collected in `references/official-sources.md`:
SvelteKit docs, the OWASP cheat sheets (Authentication, Session Management,
Authorization, Password Storage, CSRF, JWT), the OAuth 2.0 and OIDC specs, and
the WebAuthn specification.

## What SvelteKit gives you (and why it shapes auth)

SvelteKit's request model is load-bearing for auth. Design with it, not against
it. The mechanics that matter most:

- `hooks.server.ts` `handle` runs on every server request before load functions
  and endpoints. It is the natural place to read the session cookie, resolve the
  user, and populate `event.locals`. It is a checkpoint, not a wall: it does not
  by itself protect any route. Docs: https://svelte.dev/docs/kit/hooks
- `event.locals` is per-request server state. Put the authenticated principal
  (`locals.user`, `locals.session`) there. Never place per-user state in module
  scope; server modules are shared across requests and would leak between users.
  Docs: https://svelte.dev/docs/kit/state-management
- `event.cookies` sets and reads cookies with explicit flags. Session cookies
  should be `HttpOnly`, `Secure`, `SameSite` (usually `lax`), and scoped with
  `Path`. Note SvelteKit requires a `path` when setting a cookie.
  Docs: https://svelte.dev/docs/kit/@sveltejs-kit#Cookies
- `+page.server.ts` and `+server.ts` run only on the server and are where
  authorization decisions belong. Universal `load` in `+page.ts` also runs in
  the browser, so it must never be the only guard.
  Docs: https://svelte.dev/docs/kit/load
- Form actions in `+page.server.ts` are server-side POST handlers. They need the
  same authentication and authorization checks as any endpoint; a protected page
  with an unprotected action is a common gap.
  Docs: https://svelte.dev/docs/kit/form-actions
- Server-only modules (`$lib/server/`, `*.server.ts`) and the `$env` modules
  (with the `PUBLIC_` prefix rule) form a hard boundary. Secrets, token-signing
  keys, and the session store must live behind it and never reach the client
  bundle. Docs: https://svelte.dev/docs/kit/server-only-modules
- SvelteKit has built-in CSRF protection that checks the `origin` header on form
  submissions. Understand its scope before relying on it, and know that
  cross-origin JSON APIs and custom flows may need additional handling.
  Docs: https://svelte.dev/docs/kit/configuration#csrf

These are expanded in the references below. Read the relevant one before making
concrete recommendations.

## Operating modes

### Mode A: design or implement

The user is adding auth or choosing an approach. Do not jump to code. First
establish the shape of the problem:

- Identity source: first-party accounts (you store users and credentials), an
  external identity provider (OAuth/OIDC), or both.
- Surface: a single SvelteKit full-stack app, SvelteKit as a
  backend-for-frontend in front of a separate API, or SvelteKit calling
  third-party APIs on the user's behalf.
- Session strategy: server-side sessions (opaque id in a cookie, state in a
  store) vs stateless tokens (signed JWT). See the decision guide.
- Authorization model: role-based (RBAC), attribute or policy-based (ABAC),
  resource-ownership, multi-tenant, or a combination.
- Threat and compliance context: what data is sensitive, who the adversaries
  are, what regulations apply.

Then recommend the simplest design that meets the threat model, and implement it
using current stable SvelteKit APIs. Reach for `references/authentication-
patterns.md` and `references/authorization-patterns.md`, and adapt the closest
file in `examples/`.

### Mode B: review and harden

The user has an auth implementation. Follow the review workflow below, run
`references/security-checklist.md`, and produce the structured report. Ground
every finding in a real file path. Classify severity honestly and give concrete
remediations, not general advice.

## Decision guidance (summary)

Full treatment, with why, when, when not, tradeoffs, and migration notes, is in
`references/authentication-patterns.md` and
`references/authorization-patterns.md`. The core decisions:

- Server-side sessions vs stateless JWTs. Sessions give instant revocation and
  small cookies at the cost of a session store lookup; stateless JWTs avoid the
  lookup but are hard to revoke before expiry and tempt developers into storing
  long-lived tokens badly. For a typical SvelteKit app that already has a
  database, server-side sessions in an `HttpOnly` cookie are often the simpler,
  safer default. Choose JWTs deliberately, usually for cross-service or
  stateless-scale reasons, and pair them with short lifetimes and a refresh and
  revocation strategy.
- First-party auth vs external providers. External IdPs (OAuth/OIDC, or a hosted
  auth service) move credential storage, MFA, and breach response to a
  specialist, at the cost of a dependency and less control. First-party auth
  keeps control and avoids the dependency, but you own password storage, reset
  flows, MFA, and breach response. Many apps combine them.
- Cookie storage vs Authorization header. For a browser talking to its own
  SvelteKit server, an `HttpOnly` cookie keeps the token out of reach of
  JavaScript (mitigating token theft via XSS) and is the usual choice. Bearer
  tokens in an `Authorization` header suit machine-to-machine and separate SPA
  or native clients, and shift the XSS burden to how the client stores the
  token.
- Route-level vs service-level authorization. Route guards are convenient but
  duplicate and drift. Enforcing authorization in the service or data layer,
  close to the resource, means every caller is covered. Use both: a coarse guard
  in hooks or load for fast rejection, and the authoritative check next to the
  data.
- RBAC vs ABAC. Roles are simple and readable until permissions depend on
  attributes (owner, tenant, state, time). ABAC or policy functions express
  those directly. Start with roles, add attribute checks (especially resource
  ownership and tenant scope) where roles cannot express the rule.

Separate authentication from authorization in every design. Enforce
authorization on the server, on every request.

## Anti-patterns (summary)

Detection heuristics and fixes are in `references/anti-patterns.md`. The ones to
scan for first:

- Protecting routes only in the browser (client-side `if (!user) goto('/login')`
  with no server check).
- Treating a decoded JWT as authorization without verifying its signature,
  issuer, audience, and expiry.
- Trusting a role, tenant, or user id sent by the client instead of deriving it
  from the authenticated session on the server.
- Missing resource-ownership checks (any logged-in user can read or mutate any
  record by changing an id).
- Missing tenant boundaries in a multi-tenant app.
- Insecure cookie flags, or session identifiers passed in URLs.
- Long-lived tokens in `localStorage` without an explicit XSS risk analysis.
- Authorization enforced only in a layout load, which sibling endpoints and
  actions bypass.
- Missing session rotation on privilege change (login, password change), open
  redirects in post-login navigation, reusable password-reset tokens, and
  logging of tokens or secrets.

## Review workflow

Work through these in order. Details for each step are in
`references/review-workflow.md`.

1. Determine framework and auth library versions (SvelteKit, Svelte, the auth
   library or provider SDK). Pin them; behavior differs across versions.
2. Verify the current official docs for the versions in use before asserting how
   an API behaves.
3. Map the authentication flows: every way a principal is established (password
   login, OAuth callback, magic link, passkey, API key, session resume).
4. Map the session or token lifecycle: creation, storage, transport, rotation,
   expiry, refresh, and revocation.
5. Map the authorization decisions: where each "is this allowed?" question is
   asked and answered, and against what data.
6. Review `hooks.server.ts` and `event.locals`: how the session is read, how the
   user is resolved, and what is trusted.
7. Review cookie and token handling: flags, scope, signing, encryption, and
   where tokens are stored on the client.
8. Review route and endpoint protection: pages, layouts, `+server.ts`, and form
   actions, including the universal vs server load distinction.
9. Review tenant isolation: is tenant scope resolved server-side and enforced on
   every query.
10. Review password and recovery flows: hashing, reset tokens, email
    verification, and MFA.
11. Review attack resistance: CSRF, XSS implications, open redirects, session
    fixation, brute-force and rate limiting, enumeration.
12. Review logging and observability: audit events present, secrets and tokens
    absent from logs.
13. Prioritize the vulnerabilities by severity and exploitability.
14. Provide concrete remediations for each finding.
15. Provide a migration plan and a security test plan.

## Output format (reviews)

When reviewing, produce a report with these exact numbered sections, in order.
Keep it concrete and skimmable, grounded in real paths. A busy tech lead should
get the gist from sections 1 to 4.

```
# SvelteKit Auth Review: <project name>

## 1. Executive summary
2 to 5 sentences: what the auth design is, the single most important finding,
and whether it needs urgent action or is basically sound. State the threat model
you assumed.

## 2. Authentication architecture score: X/10
One number with a one-line justification, using the rubric below.

## 3. Authorization architecture score: X/10
A separate number with a one-line justification. Authentication and
authorization are scored independently; a strong login with weak access control
is common.

## 4. Critical vulnerabilities
Findings that allow account takeover, auth bypass, or cross-user or cross-tenant
data access. Each: what it is, the path where it lives, how it is exploited, and
the fix. If there are none, say so explicitly.

## 5. High, medium, and low risks
Grouped by severity, ordered by exploitability within each group. Each: problem,
path, impact, remediation.

## 6. Session or token lifecycle analysis
Creation, storage, transport, rotation, expiry, refresh, and revocation. Call
out anything missing (for example no rotation on login, no server-side
revocation).

## 7. Route protection analysis
Coverage across pages, layouts, endpoints, and form actions. Identify guards
that live only in the browser or only in a layout, and any unprotected action
behind a protected page.

## 8. Tenant isolation analysis
For multi-tenant apps: where tenant scope is resolved and whether every query
enforces it. For single-tenant apps, state that this does not apply.

## 9. Immediate remediations
Low-risk, high-leverage fixes shippable now (cookie flags, an added server
check, disabling an open redirect). Each independently deployable.

## 10. Recommended target architecture
The auth and authz design you would move toward, with rationale and the
tradeoffs of the alternative you did not pick.

## 11. Migration plan
Ordered, incremental steps from current to target. Each step leaves the app
working and deployable. Note which steps force users to re-authenticate.

## 12. Security test plan
Concrete tests that encode the fixes: auth bypass attempts, cross-user and
cross-tenant access attempts, CSRF, open-redirect, brute-force, and
session-lifecycle assertions. See references/security-checklist.md.

## 13. Official references
The specific docs and standards consulted for this review, with URLs.

## 14. Verified versions and date
The SvelteKit, Svelte, and auth-library versions reviewed, the verification date,
and the method (official docs via web). If verification was not possible, say so.
```

### Scoring rubric (1 to 10, applied separately to auth and authz)

- 1 to 3: Exploitable by design. Browser-only guards, unverified tokens trusted
  as authorization, secrets in the client bundle, or trivial cross-user access.
- 4 to 6: Functional but with real gaps. Some server enforcement, but missing
  rotation, weak cookie flags, inconsistent checks, or ownership gaps that need
  attention before scaling.
- 7 to 8: Solid and intentional. Server-enforced throughout, sound session or
  token lifecycle, consistent authorization, minor hardening left.
- 9 to 10: Rigorous and defense-in-depth. Layered enforcement, rotation and
  revocation, tenant isolation with tests, audit logging, and documented threat
  model. Reserve for evidence, not aspiration.

Anchor scores to observed code. A small app with a simple, correct cookie
session and consistent server checks can score well; scope is not the same as
maturity.

## Reference material

- `references/authentication-patterns.md`: sessions vs JWTs, first-party vs
  external, OAuth 2.0 and OIDC, passwords and hashing, magic links, passkeys and
  WebAuthn, MFA, refresh tokens, backend-for-frontend. Why/when/when-not each.
- `references/authorization-patterns.md`: RBAC, ABAC, resource ownership,
  multi-tenant and organization membership, route-level vs service-level
  enforcement, centralized vs distributed.
- `references/session-token-lifecycle.md`: cookie flags, session identifiers,
  rotation, revocation, fixation, token storage and browser-storage risks,
  logout and global logout.
- `references/anti-patterns.md`: the auth and authz anti-patterns with detection
  and remediation.
- `references/review-workflow.md`: the fifteen-step workflow expanded.
- `references/security-checklist.md`: the checklist and the security test plan.
- `references/official-sources.md`: the official docs and standards consulted.
- `references/version-verification.md`: verification date, method, and the
  stable/experimental/deprecated classification.
- `examples/`: six focused walkthroughs (cookie session, OAuth/OIDC, separate
  backend API, multi-tenant SaaS, passkeys, role-and-ownership authorization).
  Read the closest one and adapt it; do not copy verbatim.
