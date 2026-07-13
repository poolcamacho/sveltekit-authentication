# Authorization Patterns

Authentication established who the request is. Authorization decides what that
principal may do. This file covers the models and where to enforce them in a
SvelteKit app. The recurring theme: enforce on the server, close to the data, on
every request, and never trust a role, id, or tenant supplied by the client.

## Table of contents
- [The core rule: derive, do not trust](#derive)
- [Where to enforce: hooks, load, actions, services](#where)
- [Route-level vs service-level](#route-vs-service)
- [RBAC](#rbac)
- [ABAC and policy functions](#abac)
- [Resource ownership](#ownership)
- [Multi-tenant and organization membership](#multi-tenant)
- [Centralized vs distributed authorization](#centralized)
- [Layouts are not a security boundary](#layouts)

## Derive

Every authorization input that matters (user id, roles, tenant, organization
membership) must be derived on the server from the authenticated session, not
read from the request body, query string, headers, or a cookie the client can
edit. A request that says `role=admin` or `tenant=acme` proves nothing. Resolve
the principal in `hooks.server.ts` into `event.locals` from the verified session,
and make authorization decisions only from `event.locals` and from data you load
server-side. This single rule prevents a large class of privilege-escalation and
cross-tenant bugs.

## Where

SvelteKit gives several enforcement points. Use them in layers:

- `hooks.server.ts` `handle`: resolve the principal and, optionally, apply a
  coarse gate (for example reject unauthenticated requests to a path prefix).
  Convenient and central, but path-matching in hooks drifts as routes grow, so
  keep it coarse and do not make it the only check.
- Server `load` (`+page.server.ts`, `+layout.server.ts`): authorize page data.
  Good for "can this user view this page and its data". Remember a layout load
  does not protect sibling endpoints or actions.
- Form actions (`+page.server.ts`): each action is a POST handler and needs its
  own authentication and authorization check. A protected page with an
  unchecked action is a real gap.
- Endpoints (`+server.ts`): authorize every method that mutates or exposes data.
- Service and data layer (`$lib/server/`): the authoritative check, next to the
  resource, so every caller (load, action, endpoint, job) is covered.

The most robust designs put the decisive check in the service or data layer and
use the route-level checks for fast rejection and good UX, not as the only line.

## Route vs service

**Route-level.** Checks live in the route (load, action, endpoint) or in a hook
keyed on the path. Convenient and visible per route, but duplicated across
routes, easy to forget on a new route, and blind to callers that are not routes.

**Service-level.** The function that reads or writes the resource takes the
principal and enforces the rule itself, so authorization travels with the
operation. Harder to bypass, testable in isolation, and covers background jobs
and internal callers.

**Recommendation.** Use both. A coarse route or hook gate rejects obvious cases
early; the service-level check is authoritative. When they disagree, the
service-level check wins because it is closest to the data. Avoid the failure
mode where authorization is scattered and duplicated across many routes with no
central owner; centralize the policy (see below) even if you invoke it from
multiple places.

## RBAC

**What.** Permissions attach to roles; users have roles; a check asks whether the
user's role grants the permission.

**Why.** Simple to reason about and communicate. Fits apps whose access rules are
mostly "admins can do X, members can do Y".

**When.** Coarse-grained access that maps cleanly to a few roles.

**When not.** When permission depends on attributes of the specific resource
(owner, tenant, status) rather than just the user's role. Roles cannot express
"the owner of this document, or an admin of its workspace". Do not encode
attribute logic as an explosion of narrow roles.

**Rules.** Store roles server-side and read them from the session, never from the
client. Prefer permission checks (`can(user, 'invoice:refund')`) over scattered
role string comparisons, so roles can change without rewriting call sites. Avoid
one overly broad `admin` role that grants everything; scope admin powers to the
narrowest set that works. Deny by default: unknown or missing role gets no
access.

## ABAC

**What.** Attribute-based access control: a policy function decides using
attributes of the subject, the resource, the action, and the environment (for
example "editors may edit a document in `draft` state within their tenant").

**Why.** Expresses rules roles cannot, especially ownership, tenant scope, state
machines, and time windows, without role explosion.

**When.** Permissions genuinely depend on resource or context attributes. Most
real apps need some ABAC even if the coarse layer is RBAC.

**When not.** When the rules are truly just roles; do not add a policy engine for
two roles.

**Rules.** Write policies as pure, testable functions that take the principal and
the loaded resource and return allow or deny with a reason. Keep them in one
place (`$lib/server/authz/`) and call them from routes and services. Load the
resource first, then authorize against it; you cannot check ownership of a record
you have not fetched. Deny by default.

## Ownership

**What.** The most common attribute check: may this principal act on this
specific resource, typically because they own it or belong to its container.

**Why.** Without it, any authenticated user reads or mutates any record by
changing an id in the URL or body (an insecure-direct-object-reference class of
bug, one of the most common and highest-impact authorization flaws).

**When.** Any time a route or endpoint takes a resource id. Effectively always.

**Rules.** Never assume that being logged in authorizes acting on an arbitrary
id. Load the resource, then check that it belongs to the principal (or that the
principal has a role granting cross-owner access), and return a not-found or
forbidden response otherwise. Prefer scoping the query itself
(`where owner_id = :user`) so an unauthorized row is never fetched, and pair it
with an explicit check. Test this directly: as user A, attempt to read and mutate
user B's resource and assert denial.

## Multi-tenant

**What.** One application serving many tenants (organizations, workspaces). Every
request must be scoped to exactly one tenant the principal belongs to, and no
query may cross that boundary.

**Why.** Tenant leakage (one tenant seeing another's data) is the highest-
severity bug class in a SaaS. It usually comes from a query that forgot the
tenant scope or a tenant id trusted from the client.

**Rules.**
- Resolve the tenant server-side, early (in `hooks.server.ts` from the host,
  path, or session), into `event.locals.tenant`. Never re-derive it from client
  input downstream.
- Verify membership: the principal must belong to the resolved tenant, with a
  role in it. Check this once for the tenant subtree and again at the data layer.
- Make tenant-scoped data access the default and the easy path. Provide query
  helpers that require a tenant id so an unscoped query is the awkward exception.
  Add database row-level security as a second layer where available. Do both.
- Test cross-tenant isolation explicitly: as a member of tenant A, attempt to
  access tenant B's resources and assert denial. This test belongs in the
  definition of done. See `examples/multi-tenant-saas.md`.

**Organization membership.** When users belong to multiple organizations with
different roles, model the (user, org, role) relationship explicitly and resolve
the active organization per request. Authorization then depends on the role in
the active org, not a global role.

## Centralized

**Centralized.** One policy module (or service) answers all authorization
questions; routes and services call it. Consistent, auditable, and easy to change
in one place. Preferred for most apps, because scattered checks drift and one
missed route is a breach.

**Distributed.** Each service or bounded context owns its authorization. Fits
large systems with independent teams and clear boundaries, at the cost of
consistency and central auditability.

**Recommendation.** Centralize the policy definitions even if you enforce them in
many places. A single `$lib/server/authz/` that exposes `can(...)` and policy
functions, invoked from hooks, loads, actions, endpoints, and services, gives one
source of truth without forcing all enforcement through one chokepoint.

## Layouts

A `+layout.server.ts` load runs for its subtree of pages, so it is tempting to
put the only authorization check there. This is a trap. Layout loads do not run
for `+server.ts` endpoints or for form actions, and universal `+layout.ts` runs
in the browser too. An attacker calling the endpoint or action directly bypasses
a layout-only guard entirely. Use layout loads for shell-wide concerns (loading
the session, redirecting unauthenticated users to login for UX), but enforce the
authoritative authorization in each endpoint, action, and service. Treat a
layout guard as convenience, not as the boundary.
