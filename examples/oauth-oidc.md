# Example: OAuth 2.0 / OpenID Connect Application

**Profile.** A SvelteKit app that authenticates users through an external identity
provider using OpenID Connect (social login or enterprise SSO). The provider owns
credentials and often MFA; the app confirms identity via the ID token, then
establishes its own session so the rest of the app does not depend on the
provider on every request.

**Threat model assumed.** Callback CSRF and token substitution, ID-token forgery,
and open redirects on post-login navigation. Web attackers as in the cookie-session
example.

## Folder tree

```
app/
├── src/
│   ├── hooks.server.ts                  # resolve app session -> locals
│   ├── lib/
│   │   └── server/
│   │       ├── auth/
│   │       │   ├── oidc.ts              # client config, PKCE, token validation
│   │       │   ├── session.ts          # app session create/rotate/revoke
│   │       │   └── redirect.ts         # safeRedirect(): allowlist same-origin
│   │       └── db/client.ts
│   └── routes/
│       └── (auth)/
│           ├── login/+server.ts        # build authorize URL, set state+nonce+PKCE
│           └── callback/+server.ts     # validate, exchange, create app session
└── e2e/                                # state tampering, bad-aud, redirect tests
```

## Flow (Authorization Code with PKCE)

1. `login/+server.ts` generates a PKCE `code_verifier`, a random `state`, and a
   `nonce`, stores them server-side (or in a short-lived signed, `HttpOnly`
   cookie), and redirects to the provider's authorize endpoint with the
   `code_challenge`.
2. The provider authenticates the user and redirects back to `callback/+server.ts`
   with a `code` and the `state`.
3. The callback verifies `state` matches, exchanges the `code` for tokens using
   the `code_verifier` and the client secret (server-side only), and fully
   validates the ID token: signature against the provider's JWKS, `iss`, `aud`,
   `exp`, and `nonce`.
4. On success, the app creates its own session (as in `cookie-session.md`),
   rotates the id, sets the `HttpOnly` cookie, and redirects to a validated,
   same-origin destination via `safeRedirect`.

## Rules

- Authorization Code with PKCE only; do not use the implicit flow.
- Validate `state` (callback CSRF) and `nonce` (token binding). Reject on
  mismatch.
- Validate the ID token fully and pin expected algorithms; a decoded token is not
  proof.
- Keep the client secret and any signing keys in `$env/*/private`, never in the
  browser.
- Do not forward the provider's access token to the browser. Establish your own
  session. If you must call provider APIs later, hold that token server-side (see
  `examples/separate-backend-api.md`).
- Constrain the post-login redirect to an allowlisted, same-origin path to
  prevent open redirects.

## Why this shape

- `server/auth/oidc.ts` centralizes provider config and token validation, so the
  verification steps are in one reviewed place, not scattered across routes.
- The app session decouples the rest of the app from the provider and gives you
  revocation the provider cannot grant.
- `safeRedirect` makes the open-redirect defense explicit and reusable.

## Watch-outs

- Skipping `state` or `nonce` validation is a real vulnerability, not an
  optimization.
- Trusting the ID token without signature and claim checks is equivalent to no
  authentication.
- Verify the exact validation steps in the provider's docs and your OIDC
  library's docs; providers differ.

## Score anchor

A correct implementation is 8 to 9 out of 10. Automatic deductions for missing
`state`/`nonce` checks, unvalidated ID tokens, secrets reaching the client, or an
unguarded post-login redirect.

## References
- OpenID Connect Core: https://openid.net/specs/openid-connect-core-1_0.html
- OAuth 2.0 Security BCP: https://datatracker.ietf.org/doc/html/rfc9700
- PKCE (RFC 7636): https://datatracker.ietf.org/doc/html/rfc7636
- SvelteKit endpoints: https://svelte.dev/docs/kit/routing#server
