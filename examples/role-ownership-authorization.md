# Example: Role and Ownership Authorization

**Profile.** A SvelteKit app where access depends on both a coarse role (RBAC) and
fine-grained resource ownership (an ABAC-style attribute check). This is the
common real-world shape: roles handle "admins can do X", and ownership handles
"the person who created this record, or an admin, can edit it". Authentication can
be any of the other examples; this file focuses on the authorization layer and how
to keep it consistent and server-enforced.

**Threat model assumed.** Privilege escalation (a member acting as an admin) and
insecure direct object reference (any logged-in user acting on another user's
record by changing an id). Both are among the most common high-impact
authorization flaws.

## Folder tree

```
app/
├── src/
│   ├── hooks.server.ts                   # resolve user + roles -> locals
│   ├── lib/
│   │   └── server/
│   │       ├── authz/
│   │       │   ├── permissions.ts        # role -> permission mapping
│   │       │   ├── policies.ts           # ownership/attribute policy functions
│   │       │   └── require.ts            # requireUser(), requirePermission()
│   │       └── services/
│   │           └── documents.ts          # loads resource, then authorizes
│   └── routes/
│       └── (app)/
│           └── documents/
│               └── [id]/
│                   ├── +page.server.ts   # load: ownership check
│                   └── +server.ts        # PATCH/DELETE: ownership + permission
└── e2e/                                  # escalation + cross-user access tests
```

## Flow

1. `hooks.server.ts` resolves the user and their roles from the session into
   `event.locals`. Roles come from the server, never from client input.
2. Coarse checks use permissions derived from roles:
   `requirePermission(event, 'document:delete')` in `permissions.ts`. Prefer
   permission names over scattered role-string comparisons, so roles can change
   without rewriting call sites.
3. Fine checks load the resource first, then authorize against it:
   `services/documents.ts` fetches the document scoped to the user where possible
   (`where id = :id and owner_id = :user`) and calls a policy from `policies.ts`
   (owner, or an admin with the permission) before returning or mutating. Deny by
   default; return not-found or forbidden otherwise.
4. Both the page load and the mutating endpoint apply the checks; the endpoint is
   not left unguarded behind a protected page.

## Why this shape

- `server/authz/` centralizes the policy: one place defines permissions and
  ownership rules, invoked from loads, endpoints, actions, and services.
  Centralizing the definition prevents the drift that scattered, copied checks
  cause.
- Loading the resource before authorizing is what makes ownership checks possible;
  you cannot check ownership of a record you have not fetched. Scoping the query
  to the user is defense in depth so an unauthorized row is never fetched.
- Roles handle the coarse layer, policy functions handle the attribute layer, and
  neither is expressed as an explosion of narrow roles.

## Rules

- Derive roles and user id server-side from the session; never trust a client
  `role` or `userId`.
- Every handler that takes a resource id performs an ownership or role check;
  being logged in is not authorization for an arbitrary id.
- Deny by default: unknown role or missing permission gets no access.
- Scope admin to specific permissions; avoid one all-bypassing `admin` role.
- Put the authoritative check in the service layer so every caller is covered, and
  use route-level checks for fast rejection.

## Watch-outs

- The most common bug here is a handler that fetches by id and returns it with
  only an "is logged in" check. Test cross-user access directly: as user A, try
  user B's document id and assert denial.
- A layout-only or browser-only check does not protect the endpoint; the endpoint
  needs its own check.

## Score anchor

A consistent, centralized, server-enforced version is 8 to 9 out of 10.
Deductions for trusting client-supplied roles, missing ownership checks,
authorization only in a layout, or one over-broad admin role.

## References
- Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- Server load and actions: https://svelte.dev/docs/kit/load
- Form actions: https://svelte.dev/docs/kit/form-actions
