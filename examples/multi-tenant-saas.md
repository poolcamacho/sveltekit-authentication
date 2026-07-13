# Example: Multi-Tenant SaaS Authorization

**Profile.** One SvelteKit application serving many tenants (organizations or
workspaces), where users can belong to more than one organization with different
roles. The dominant pressure is authorization, not login: every request must be
scoped to exactly one tenant the principal belongs to, and no query may cross that
boundary. Authentication can be any of the other examples; this file focuses on
the authorization layer.

**Threat model assumed.** The highest-severity class is tenant leakage: one tenant
reading or mutating another's data, usually via an unscoped query or a tenant id
trusted from the client. Also privilege escalation within a tenant.

## Folder tree

```
app/
├── src/
│   ├── hooks.server.ts                   # resolve tenant EARLY -> locals.tenant
│   ├── app.d.ts                          # App.Locals: { user, tenant, role }
│   ├── lib/
│   │   └── server/
│   │       ├── tenancy/
│   │       │   ├── resolve.ts            # host/path/session -> tenant id
│   │       │   ├── membership.ts         # verify (user, tenant) + active role
│   │       │   └── authorize.ts          # can(user, role, action, resource)
│   │       └── db/
│   │           ├── client.ts
│   │           └── scoped.ts             # helpers that REQUIRE a tenant id
│   └── routes/
│       └── (tenant)/
│           ├── +layout.server.ts         # verify membership for the subtree
│           └── [workspace]/
│               ├── projects/+page.server.ts
│               └── settings/+server.ts   # authorize via tenancy/authorize.ts
└── e2e/                                  # MUST include cross-tenant isolation tests
```

## Flow

1. `hooks.server.ts` resolves the tenant early from the host (subdomain) or the
   path, and the user from the session, into `event.locals.tenant`,
   `event.locals.user`, and the active `role`. Downstream code never re-derives
   tenant from client input.
2. `(tenant)/+layout.server.ts` verifies the user is a member of the resolved
   tenant, for the whole subtree, as a fast gate.
3. Each page load, action, and endpoint calls `tenancy/authorize.ts` for the
   authoritative decision against the loaded resource, and reads and writes data
   only through `db/scoped.ts`, which requires a tenant id.
4. The database enforces row-level security keyed to the tenant as a second layer.

## Why this shape

- A first-class `server/tenancy/` layer makes "is this request scoped correctly?"
  a single, reviewable thing. Scattering tenant checks across features is how
  leaks happen.
- `db/scoped.ts` makes tenant-scoped access the default and an unscoped query the
  awkward exception. Row-level security is the belt to that pair of suspenders;
  do both.
- Membership and role are resolved server-side and typed in `app.d.ts`, so no
  handler trusts a client-supplied tenant or role.

## Rules

- Resolve tenant server-side, early, into `locals`. Never from the request body,
  query, or an editable cookie.
- Verify membership, then authorize each action against the loaded resource and
  the active role. Deny by default.
- Do not let features re-implement authorization; they call
  `tenancy/authorize.ts`.
- Scope every query to the tenant; treat any reachable-without-tenant query or
  cache as a finding. Module-level caches are especially dangerous (see
  `references/anti-patterns.md`, missing tenant boundaries).

## Decisions to surface

- Subdomain (`acme.app.com`) vs path (`app.com/acme`) tenancy. This affects
  routing (hooks plus `reroute` vs a `[workspace]` param), cookies, and TLS.
  Record it in an ADR; it is costly to change later.
- Isolation strategy: shared schema with a `tenant_id` column plus row-level
  security, schema-per-tenant, or database-per-tenant. This shapes `server/db/`
  and `server/tenancy/`.
- Admin scope: a tenant admin must not become a cross-tenant admin. Scope admin
  powers to the tenant.

## Watch-outs

- Cross-tenant isolation tests are structural, not optional. A suite that, as a
  member of tenant A, tries to read and mutate tenant B's resources through every
  entry point (including list endpoints, which must not leak B's rows) and asserts
  denial belongs in the definition of done.

## Score anchor

A rigorous version is 8 to 9 out of 10. Automatic deductions for tenant checks
scattered per-feature, unscoped DB helpers as the default path, tenant ids trusted
from the client, or missing cross-tenant isolation tests.

## References
- Hooks: https://svelte.dev/docs/kit/hooks
- Advanced routing (groups, reroute): https://svelte.dev/docs/kit/advanced-routing
- State management (SSR safety): https://svelte.dev/docs/kit/state-management
- Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
