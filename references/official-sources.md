# Official Sources

The official documentation and standards to consult when reviewing or building
SvelteKit authentication and authorization. Prefer these over blog posts and
memory. Each entry notes what it covers. Re-verify at run time, since docs and
recommended parameters change.

## SvelteKit and Svelte

- SvelteKit docs: https://svelte.dev/docs/kit
  The framework reference: routing, load, actions, hooks, adapters, config.
- Hooks (`handle`, `handleFetch`, `handleError`): https://svelte.dev/docs/kit/hooks
  Where to resolve the session and populate `event.locals` per request.
- Loading data (server vs universal load): https://svelte.dev/docs/kit/load
  The server-only vs runs-in-browser distinction that governs where to authorize.
- Form actions: https://svelte.dev/docs/kit/form-actions
  Server-side POST handlers that need their own auth checks.
- Cookies API: https://svelte.dev/docs/kit/@sveltejs-kit#Cookies
  Setting and clearing cookies, flags, and the `path` requirement.
- Server-only modules: https://svelte.dev/docs/kit/server-only-modules
  The hard boundary for secrets, keys, and the session store.
- Environment variables (`$env`): https://svelte.dev/docs/kit/$env-static-private
  Private vs `PUBLIC_` and what reaches the client bundle.
- State management (SSR safety): https://svelte.dev/docs/kit/state-management
  Why per-user state must not live in module scope.
- Configuration, including CSRF: https://svelte.dev/docs/kit/configuration#csrf
  The built-in origin-check CSRF protection and its scope.
- Advanced routing (groups, `reroute`): https://svelte.dev/docs/kit/advanced-routing
  Useful for subdomain and path-based multi-tenancy.
- Svelte docs (runes, templating, `{@html}`): https://svelte.dev/docs/svelte
  Reactivity model and the XSS-relevant templating behavior.

## OWASP guidance

- Authentication Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- Session Management Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- Authorization Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- Password Storage Cheat Sheet (current hashing parameters, do not memorize):
  https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- Cross-Site Request Forgery Prevention Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- Cross-Site Scripting Prevention Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- JSON Web Token for Java (JWT security guidance, framework-agnostic principles):
  https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html
- Multifactor Authentication Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
- Forgot Password Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- OWASP Application Security Verification Standard (ASVS), for a structured
  verification baseline: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Top 10 (context on the common risk classes):
  https://owasp.org/www-project-top-ten/

## Standards and specifications

- OAuth 2.0 (RFC 6749): https://datatracker.ietf.org/doc/html/rfc6749
- OAuth 2.0 Security Best Current Practice:
  https://datatracker.ietf.org/doc/html/rfc9700
- PKCE (RFC 7636): https://datatracker.ietf.org/doc/html/rfc7636
- OpenID Connect Core: https://openid.net/specs/openid-connect-core-1_0.html
- JSON Web Token (RFC 7519): https://datatracker.ietf.org/doc/html/rfc7519
- Web Authentication (WebAuthn), W3C Recommendation:
  https://www.w3.org/TR/webauthn-2/
- HTTP State Management (cookies, RFC 6265) and the cookie-prefix draft for
  `__Host-`: https://datatracker.ietf.org/doc/html/rfc6265

## Repositories and release notes

- SvelteKit repository: https://github.com/sveltejs/kit
- Svelte repository: https://github.com/sveltejs/svelte
- SvelteKit releases: https://github.com/sveltejs/kit/releases
- Svelte releases: https://github.com/sveltejs/svelte/releases

## Libraries (verify maintenance and current docs before adopting)

Do not treat any single library as the one correct choice. When a project uses
one, read its own current documentation for exact flows and security notes:

- The OAuth/OIDC client or auth library in use (for example a maintained OIDC
  client), for its documented Authorization Code with PKCE flow and token
  validation steps.
- The JWT library in use, for correct verification and algorithm pinning.
- The WebAuthn/passkey library in use, for registration and authentication
  ceremony verification.
- The password-hashing library in use (argon2 or bcrypt family), for parameter
  configuration aligned to current OWASP guidance.
