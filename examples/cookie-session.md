# Example: Cookie-based Session Application

**Profile.** A single SvelteKit full-stack app with first-party accounts and a
database. Users log in with a password (or a magic link); the server keeps
sessions and hands the browser an opaque id in an `HttpOnly` cookie. This is a
common, robust default when you already have a database, because revocation is
trivial and the browser never handles a readable token.

**Threat model assumed.** Web attackers who can send forged requests and attempt
credential stuffing, plus the risk of XSS. No requirement for cross-service
stateless validation.

## Folder tree

```
app/
├── src/
│   ├── hooks.server.ts                 # read cookie, resolve session -> locals
│   ├── app.d.ts                        # App.Locals: { user?, session? }
│   ├── lib/
│   │   └── server/
│   │       ├── auth/
│   │       │   ├── session.ts          # create/rotate/revoke, hashed id in store
│   │       │   ├── password.ts         # hash + verify (OWASP params)
│   │       │   └── rate-limit.ts       # per-account and per-source limits
│   │       ├── authz/
│   │       │   └── guards.ts           # requireUser(), can()
│   │       └── db/
│   │           └── client.ts
│   └── routes/
│       ├── (auth)/
│       │   ├── login/+page.server.ts   # action: verify, rotate session, set cookie
│       │   └── logout/+server.ts       # POST: revoke session, clear cookie
│       └── (app)/
│           ├── +layout.server.ts       # UX guard: redirect anon to /login
│           └── settings/+page.server.ts# authoritative check via requireUser()
└── e2e/                                # bypass, rotation, revocation tests
```

## Flow

1. `hooks.server.ts` reads the session cookie, hashes the presented id, looks it
   up in the store, and sets `event.locals.user` and `event.locals.session` (or
   leaves them undefined). It does not itself protect routes.
2. The login action verifies the password with the hashing library, then creates
   a new session and sets the cookie. It rotates the id on login to defeat
   fixation.
3. Protected server loads and actions call `requireUser(event)` (which throws a
   redirect or 401 if absent) and then `can(...)` for finer checks.
4. Logout revokes the session server-side and clears the cookie with the same
   attributes used to set it.

## Cookie and session rules

- Cookie flags: `HttpOnly`, `Secure`, `SameSite=lax`, scoped `Path`, sensible
  `Max-Age`, plus a server-enforced idle timeout. SvelteKit requires `path` on
  `cookies.set`.
- Identifier: from a CSPRNG, high entropy, meaningless. Store a hash of the id,
  not the raw id.
- Rotation on login and password change; server-side revocation for logout,
  reset, and global logout.
- See `references/session-token-lifecycle.md` for the full lifecycle.

## Why this shape

- The security-critical code lives under `$lib/server/`, unreachable from the
  client bundle. Passwords, the session store, and the DB client never leak to
  the browser.
- Authentication (`server/auth/`) and authorization (`server/authz/`) are
  separate modules, matching the two distinct problems.
- The layout guard is UX only; the authoritative checks are in each load and
  action, so a direct endpoint call cannot bypass a layout.

## Watch-outs

- Do not make the layout load the only guard; endpoints and actions need their
  own checks.
- Do not skip rotation on login, or fixation becomes possible.
- Rate-limit login and magic-link issuance from a shared store so limits hold
  across instances.

## Score anchor

A clean, consistent version of this is 7 to 9 out of 10 for a single app.
Deductions for browser-only or layout-only guards, missing rotation, weak cookie
flags, or unscoped resource access.

## References
- Hooks: https://svelte.dev/docs/kit/hooks
- Cookies: https://svelte.dev/docs/kit/@sveltejs-kit#Cookies
- Server-only modules: https://svelte.dev/docs/kit/server-only-modules
- Password storage (parameters): https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
