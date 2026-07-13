# Example: SvelteKit with a Separate Backend API (Backend-for-Frontend)

**Profile.** SvelteKit serves the frontend and acts as a backend-for-frontend
(BFF) in front of a separate API (yours or a third party) that authenticates with
bearer tokens. The browser talks only to SvelteKit over a same-origin cookie
session; SvelteKit holds the API tokens server-side and calls the API
server-to-server. The goal is to keep access and refresh tokens out of the
browser entirely.

**Threat model assumed.** Token theft via XSS (the main reason to adopt a BFF),
plus CSRF against the same-origin session and the usual web attackers.

## Folder tree

```
app/
├── src/
│   ├── hooks.server.ts                  # resolve app session -> locals
│   ├── lib/
│   │   └── server/
│   │       ├── auth/
│   │       │   ├── session.ts           # app cookie session
│   │       │   └── token-store.ts       # per-session API tokens, server-side
│   │       └── api/
│   │           └── client.ts            # calls downstream API, attaches token
│   └── routes/
│       ├── (auth)/login/+page.server.ts # obtain API tokens, store server-side
│       └── (app)/
│           ├── +page.server.ts          # load via server API client
│           └── things/+server.ts        # proxy/mutate via server API client
└── e2e/                                 # assert no token in browser, session tests
```

## Flow

1. Login (password, or OIDC as in `oauth-oidc.md`) yields API access and refresh
   tokens. SvelteKit stores them server-side, keyed to the app session (in
   `token-store.ts`), and sets only the `HttpOnly` app-session cookie in the
   browser.
2. Every request from the browser carries the app-session cookie. SvelteKit
   resolves the session in `hooks.server.ts`, then server loads and endpoints use
   `server/api/client.ts`, which attaches the stored bearer token in the
   `Authorization` header on the server-to-server call.
3. When the API access token expires, the server API client uses the stored
   refresh token to obtain a new one, rotating the refresh token and detecting
   reuse. The browser is never involved.
4. Logout revokes the app session and the stored tokens server-side.

## Why this shape

- The browser holds no API token, so XSS cannot exfiltrate one. This is the core
  benefit over shipping bearer tokens to a SPA and keeping them in `localStorage`.
- `token-store.ts` centralizes the sensitive tokens under `$lib/server/`, out of
  the client bundle.
- The app presents a same-origin, cookie-based surface, so SvelteKit's built-in
  CSRF origin check and `SameSite` cookies apply to the browser-facing side.

## Rules

- Store API access and refresh tokens server-side, bound to the session; never
  send them to the browser.
- Apply CSRF defenses to the browser-facing endpoints, since they are
  cookie-authenticated (understand the built-in origin check and supplement for
  any custom JSON endpoints).
- Do not turn the BFF into an open proxy: authorize each proxied operation on the
  SvelteKit side too, do not blindly forward arbitrary requests.
- Handle refresh-token rotation and reuse detection per current OAuth guidance.

## When not to use a BFF

- When the client legitimately must call the API directly (a public API, a native
  app), the extra hop adds latency without the token-secrecy benefit.
- When the downstream API and frontend are the same service, a plain cookie
  session (see `cookie-session.md`) is simpler.

## Score anchor

A BFF that keeps tokens server-side, authorizes proxied calls, and handles
refresh correctly is 8 to 9 out of 10. Deductions for tokens leaking to the
browser, an open proxy with no per-operation authorization, or missing CSRF
handling on cookie-authenticated endpoints.

## References
- Server-only modules: https://svelte.dev/docs/kit/server-only-modules
- handleFetch (server-side fetch): https://svelte.dev/docs/kit/hooks#server-hooks-handlefetch
- OAuth 2.0 Security BCP: https://datatracker.ietf.org/doc/html/rfc9700
