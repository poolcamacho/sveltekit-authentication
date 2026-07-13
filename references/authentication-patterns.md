# Authentication Patterns

How principals are established in a SvelteKit app. Each pattern lists what it is,
why it exists, when to use it, when not to, tradeoffs, and how it maps onto
SvelteKit mechanics. None is universally correct. Choose against the threat model
and the surface, and verify the exact current behavior of any library or provider
in its own docs before relying on it.

## Table of contents
- [Server-side sessions](#sessions)
- [Stateless JWT access tokens](#jwt)
- [Refresh tokens](#refresh)
- [Password authentication and hashing](#passwords)
- [OAuth 2.0 and OpenID Connect](#oauth)
- [Magic links](#magic-links)
- [Passkeys and WebAuthn](#passkeys)
- [Multi-factor authentication](#mfa)
- [First-party vs external providers](#first-party-vs-external)
- [Backend-for-frontend in front of a separate API](#bff)

## Sessions

**What.** On successful authentication the server creates a session record and
sends the client an opaque, high-entropy session identifier in an `HttpOnly`
cookie. Session state (user id, expiry, metadata) lives server-side in a store
(database, Redis, or similar). Each request resolves the id back to the session
in `hooks.server.ts` and populates `event.locals`.

**Why.** The cookie carries no user data, only a random id, so tampering and
inspection gain nothing. Revocation is immediate: delete the row. The client
never handles a token that JavaScript could read, because the cookie is
`HttpOnly`.

**When.** A default worth reaching for when the app already has a database or a
cache, especially a single SvelteKit full-stack app. It keeps the security model
simple and revocation trivial.

**When not.** When there is no server-side store and you cannot add one, or when
many independent services must validate the credential without a shared session
store. Cross-service, stateless-scale situations push toward tokens.

**Tradeoffs.** A store lookup per request (usually cheap and cacheable) in
exchange for immediate revocation and small, meaningless cookies. Requires
generating identifiers with a cryptographically secure random source and enough
entropy, and storing them in a way that resists theft from the store (store a
hash of the id, not the id itself, so a store read does not yield usable
session tokens).

**SvelteKit mapping.** Read the cookie in `handle`, look up the session, set
`event.locals.user` and `event.locals.session`. Set and clear the cookie with
`event.cookies.set` / `event.cookies.delete`, always with `path` and secure
flags. See `examples/cookie-session.md` and
`references/session-token-lifecycle.md`.

## JWT

**What.** A JSON Web Token is a signed (and optionally encrypted) set of claims
the server issues and later verifies by checking the signature, rather than by a
store lookup. Used as a stateless access token.

**Why.** No per-request store lookup; any service holding the verification key
can validate the token. Useful across service boundaries and for stateless
horizontal scale.

**When.** Cross-service authentication, a separate API that must validate
credentials without calling back to an auth service, or scale patterns where a
central session store is a bottleneck. Access tokens from an external IdP are
often JWTs you validate.

**When not.** As a lazy substitute for sessions in a single app. A JWT cannot be
revoked before it expires without reintroducing server-side state (a denylist or
a short-lived-token-plus-refresh design), which erases much of the stateless
benefit. If you need instant logout and you have a database, sessions are
simpler.

**Tradeoffs.** Statelessness vs revocability. Mitigate by keeping access-token
lifetimes short (minutes) and pairing with refresh tokens and, where needed, a
revocation list. Verify signature, issuer (`iss`), audience (`aud`), and expiry
(`exp`) on every use; a decoded-but-unverified token is not authentication.
Never put secrets in a JWT payload; it is signed, not (by default) encrypted, and
is readable by anyone holding it.

**SvelteKit mapping.** Validate the token in `handle` using a vetted library and
keys from `$env/static/private` or `$env/dynamic/private`. Store it in an
`HttpOnly` cookie for a browser client, not in `localStorage`. See the JWT and
token-storage sections of `references/session-token-lifecycle.md`.

## Refresh

**What.** A long-lived credential used only to obtain new short-lived access
tokens, so access tokens can expire quickly without forcing frequent re-login.

**Why.** Short access-token lifetimes limit the damage window of a stolen access
token; the refresh token lets sessions persist without keeping access tokens
long-lived.

**When.** Any stateless-token design that also wants both short access-token
lifetimes and durable sessions. Common with OAuth/OIDC.

**When not.** A pure server-side session design usually does not need separate
refresh tokens; the session itself is the durable credential.

**Tradeoffs.** Refresh tokens are high-value: theft grants long-term access.
Store them server-side where possible, bind them to a session, rotate them on
each use, and detect reuse of a rotated token as a theft signal (revoke the
family). Deliver them to browsers only in `HttpOnly` cookies. Follow the current
OAuth security guidance for the exact rotation and reuse-detection behavior.

## Passwords

**What.** First-party credential: the user proves identity with a secret you
store as a salted, slow hash and verify on login.

**Why.** No external dependency, full control over the flow.

**When.** You need self-contained accounts and accept ownership of storage,
reset, MFA, and breach response.

**When not.** When an external IdP better fits the users (enterprise SSO, social
login) or when you would rather not carry the liability of storing credentials.

**Tradeoffs and rules.**
- Hash with a memory-hard or purpose-built algorithm from the argon2 or bcrypt
  families (scrypt and PBKDF2 are also standards-recognized in specific
  contexts). Do not invent cost parameters. Take current parameters from the
  OWASP Password Storage Cheat Sheet, which is dated and updated, and record the
  chosen parameters. Never use a general-purpose fast hash (MD5, SHA-256 alone)
  for passwords.
- Never store or log plaintext passwords, and never email them.
- Enforce length-friendly policies (allow long passphrases, do not cap short),
  screen against known-breached passwords, and rate-limit login (see
  brute-force in `references/session-token-lifecycle.md` and the checklist).
- Rotate the session identifier on successful login and on password change to
  defeat session fixation.
- On login failure, return a generic message and comparable timing to reduce
  username enumeration.

**SvelteKit mapping.** Do all hashing and verification in server-only code
(`$lib/server/`). Handle login as a form action or endpoint, set the session
cookie on success, and apply rate limiting in `handle` or the action.

## OAuth

**What.** OAuth 2.0 is a delegated-authorization framework; OpenID Connect (OIDC)
layers authentication on top, adding an ID token and a userinfo endpoint so you
learn who the user is. Use the Authorization Code flow with PKCE for web apps.

**Why.** Offload credential handling and often MFA to a provider, let users bring
an existing identity, and gain access to provider APIs with scoped tokens.

**When.** Social login, enterprise SSO, or any case where a provider should own
authentication. OIDC (not bare OAuth) when your goal is to authenticate the user,
because OAuth alone is about access delegation, not proving identity.

**When not.** When a single first-party account is simpler and no external
identity is needed, or when the added redirect-based complexity and provider
dependency are not justified.

**Tradeoffs and rules.**
- Use Authorization Code with PKCE; do not use the implicit flow (deprecated for
  security reasons in current guidance).
- Generate and verify the `state` parameter to prevent CSRF on the callback, and
  the `nonce` to bind the ID token to the request.
- Validate the ID token fully: signature, `iss`, `aud`, `exp`, and `nonce`.
  Follow the provider's documented validation steps and the OIDC spec.
- Keep client secrets server-side (`$env/*/private`). The callback handler is a
  `+server.ts` route or an action; never expose the secret to the browser.
- After the provider confirms identity, establish your own session (cookie
  session or your token) rather than forwarding the provider's access token to
  the browser. This is where OAuth meets the rest of your auth design.

**SvelteKit mapping.** Initiate the redirect from a server route, handle the
callback in `+server.ts`, verify tokens with a vetted OIDC library, then create
your session. See `examples/oauth-oidc.md`.

## Magic links

**What.** Passwordless email authentication: the server emails a single-use,
short-lived, high-entropy link; clicking it authenticates and creates a session.

**Why.** No password to store, reset, or leak; low friction for users.

**When.** Consumer apps where email possession is an acceptable factor and users
dislike passwords. Often combined with a second factor for sensitive actions.

**When not.** When email is a weak factor for your threat model, when speed
matters more than email round-trips, or when offline or shared-inbox scenarios
make email links risky.

**Tradeoffs and rules.** The link token must be single-use, short-lived, stored
hashed, and invalidated on use or expiry. Rate-limit issuance to prevent inbox
flooding and to slow enumeration. Beware that email link scanners and prefetchers
can consume a single-use link; design for that (for example a confirmation step).
Treat the emailed token like a password-equivalent secret in logs and storage.

## Passkeys

**What.** WebAuthn credentials (passkeys): the browser and an authenticator
create a public/private key pair per site; the private key never leaves the
device (or the user's synced credential provider). Authentication is a signed
challenge, phishing-resistant by design because credentials are bound to the
origin.

**Why.** Strong, phishing-resistant authentication with no shared secret to steal
in a breach and no password to phish. Increasingly a first-class option.

**When.** Apps that want strong, modern authentication and whose users have
compatible devices. Excellent as a primary factor or a strong second factor.
Offer alongside a fallback for users who cannot use passkeys yet.

**When not.** As the only method when a meaningful share of users cannot register
one, without a recovery path. Account recovery is the hard part of passkey
systems; design it before shipping.

**Tradeoffs and rules.** Use a maintained WebAuthn library for registration and
authentication ceremonies; do not hand-roll the CBOR and attestation parsing.
Verify the challenge, origin, and relying-party id server-side. Store public keys
and sign counts server-side. Plan recovery (a second passkey, another factor, or
a support flow) carefully, since recovery is the weakest link. Follow the WebAuthn
spec and the library's guidance for the exact verification steps.

**SvelteKit mapping.** Registration and authentication options are generated in
server routes; the browser calls the WebAuthn API; verification happens in
server-only code, then you create your session. See `examples/passkeys.md`.

## MFA

**What.** Requiring more than one factor: something known (password), something
held (TOTP app, passkey, security key), or something inherent. TOTP and WebAuthn
are common second factors.

**Why.** A stolen password alone no longer grants access, sharply reducing
account-takeover risk.

**When.** Any app protecting sensitive data or funds, and increasingly as a user
option everywhere. Step-up MFA (prompt again for sensitive actions) for
high-value operations.

**When not.** Rarely "not at all"; more often the question is which factors and
whether it is mandatory. Avoid SMS as the primary second factor where stronger
options exist, given interception and SIM-swap risk, while acknowledging it is
better than nothing for some populations.

**Tradeoffs and rules.** Provide recovery codes generated once, stored hashed,
and single-use. Rotate the session on step-up. Follow current OWASP MFA guidance
for enrollment, verification, and recovery details rather than fixed rules here.

## First-party vs external

**Decision.** First-party auth maximizes control and avoids a dependency but puts
credential storage, reset, MFA, and breach response on you. External IdPs and
hosted auth services move that liability to a specialist at the cost of a
dependency, integration work, and sometimes cost or data-residency
considerations. Hybrids are common: first-party accounts plus social login, or a
hosted service for identity with your own session on top. Decide based on team
capacity, the sensitivity of what you protect, and whether users already have an
identity you can federate. Record the decision, because switching later is costly.

## BFF

**What.** SvelteKit acts as a backend-for-frontend: the browser talks only to
SvelteKit, which holds the tokens (in `HttpOnly` cookies or server-side) and
calls the downstream API server-to-server, attaching credentials the browser
never sees.

**Why.** Keeps access and refresh tokens out of the browser entirely, mitigating
token theft via XSS, while giving the SPA a same-origin, cookie-based session.

**When.** A SvelteKit frontend in front of a separate API or third-party APIs,
especially when those use bearer tokens you do not want exposed to the browser.

**When not.** When the client legitimately must call the API directly (for
example a public API or a native client), or when the extra hop is unjustified.

**Tradeoffs.** An extra network hop and the SvelteKit server holding tokens, in
exchange for a much smaller browser attack surface. See
`examples/separate-backend-api.md`.
