# Version Verification

## Verification date and method

- Verification date: 2026-07-13 (calendar year 2026).
- Method: official documentation and repositories checked via the web, namely the
  SvelteKit and Svelte docs at svelte.dev, the SvelteKit and Svelte GitHub
  repositories and release notes, the OWASP Cheat Sheet Series, and the relevant
  IETF and W3C specifications listed in `references/official-sources.md`.

If documentation access is unavailable at run time, the agent must re-verify when
access returns and must not claim current-year verification in the meantime. State
plainly when a recommendation could not be re-verified.

## Verified stable versions

- Svelte: 5.56.4
- SvelteKit (`@sveltejs/kit`): 2.69.2
- Build tooling: Vite 8 (SvelteKit requires vite ^8.0.12)

Do not hardcode these numbers into prose recommendations. In guidance, prefer
phrasing such as "in the current stable SvelteKit". The pinned numbers live here
so a reader can see exactly what was checked.

## Stable, experimental, deprecated (auth-relevant)

**Stable and recommended to build on:**

- File-based routing and the special files (`+page`, `+layout`, `+server`,
  `+error`), route groups.
- Load functions: server load (`+page.server.ts`, `+layout.server.ts`, server-only)
  and universal load (`+page.ts`, also runs in the browser). The distinction is
  central to where authorization is enforced.
- Form actions in `+page.server.ts` (server-side POST handlers).
- Hooks: `hooks.server.ts` (`handle`, `handleFetch`, `handleError`),
  `hooks.client.ts`, and universal `hooks.ts`.
- `event.locals` for per-request server state (the authenticated principal).
- `event.cookies` for cookie handling, including the required `path` on set.
- Server-only modules (`$lib/server/`, `*.server.ts`) as a hard boundary.
- The `$env` modules with the `PUBLIC_` prefix rule.
- Built-in CSRF protection via the `origin`-header check on form submissions.
- Runes (`$state`, `$derived`, `$effect`, `$props`, `$bindable`) as the default
  reactivity model, usable in `.svelte` and `.svelte.ts` files.
- `$app/state` for application state in a runes context.
- Testing: Vitest for unit and component tests (component tests via Vitest browser
  mode with vitest-browser-svelte) and Playwright for end-to-end, which is how the
  security test plan is automated.

**Experimental (opt-in, do not recommend as a production default):**

- Remote functions (`query`, `form`, `command`, `prerender` in `.remote.ts`),
  available behind a config flag since SvelteKit 2.27. If a project uses them for
  auth-adjacent operations, apply the same server-side authorization rules as to
  any endpoint, and label the feature experimental. Present it as an alternative,
  not a default.

**Deprecated (do not build new auth on these):**

- `$app/stores`, superseded by `$app/state` (which requires runes) and subject to
  removal in a future major. Migrate session-related store usage accordingly.

**Standard-level deprecations to avoid regardless of framework version:**

- The OAuth 2.0 implicit flow. Use Authorization Code with PKCE, per current OAuth
  security best current practice.
- Fast general-purpose hashes (for example MD5, or SHA-256 alone) for passwords.
  Use an argon2 or bcrypt family algorithm with current OWASP parameters.

## Note on parameters

This skill deliberately does not pin cryptographic parameters (argon2 or bcrypt
cost factors, token lifetimes, key sizes). Those change and are context-dependent.
Take them from the current OWASP Password Storage Cheat Sheet and the relevant
provider or library documentation at the time of implementation, and record the
chosen values in the project.
