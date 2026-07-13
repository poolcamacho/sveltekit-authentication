# SvelteKit Authentication Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Install with skills](https://img.shields.io/badge/install-npx%20skills%20add-black)](https://skills.sh)
[![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-6f42c1)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
[![GitHub stars](https://img.shields.io/github/stars/poolcamacho/sveltekit-authentication?style=social)](https://github.com/poolcamacho/sveltekit-authentication/stargazers)

A reusable [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that turns Claude into a senior application security engineer for SvelteKit
authentication and authorization. It helps design an auth approach, implement it
with current stable SvelteKit APIs, review an existing setup, detect
vulnerabilities, and produce a concrete, severity-ranked remediation, migration,
and test plan.

It is deliberately not a beginner tutorial and does not promote a single auth
library as universally correct. It separates authentication (who is this request?)
from authorization (is it allowed?), insists that authorization is enforced on the
server on every request, and gives every recommendation a why, a when, a when-not,
and the tradeoffs. It uses precise security language and does not claim any design
is "completely secure".

## What it does

- Design and implement. Recommends sessions vs JWTs, first-party vs external
  providers, cookie storage vs Authorization headers, and RBAC vs ABAC, calibrated
  to the app and threat model, then implements with hooks, `event.locals`, secure
  cookies, server load, form actions, and server-only modules.
- Review and harden. Runs a structured audit and emits a report: executive
  summary, separate authentication and authorization scores (1 to 10), critical
  vulnerabilities, ranked high/medium/low risks, session and token lifecycle
  analysis, route protection analysis, tenant isolation analysis, immediate
  remediations, a target architecture, a migration plan, a security test plan,
  official references, and verified versions with a date.
- Detect anti-patterns. Browser-only route protection, treating a decoded JWT as
  authorization, trusting client-supplied roles or tenant ids, missing
  resource-ownership checks, missing tenant boundaries, insecure cookie flags,
  session ids in URLs, long-lived tokens in `localStorage`, layout-only
  authorization, missing session rotation, logging secrets, open redirects,
  reusable password-reset tokens, and over-broad admin roles, each with a
  detection heuristic and a fix.
- Cover the full surface. Session and JWT lifecycles, OAuth 2.0 and OIDC,
  passkeys and WebAuthn, magic links, password hashing (pointing to current OWASP
  parameters rather than inventing them), MFA, CSRF, XSS implications, open-redirect
  prevention, session fixation and revocation, multi-tenant authorization, and
  backend-for-frontend patterns.

## When it triggers

Adding login, sign-in, or sign-up to a SvelteKit app, asking how to protect
routes, pages, layouts, endpoints, or form actions, requesting a security review
or audit of an existing auth setup, asking "is my auth secure?", "sessions or
JWTs?", "where do I check permissions?", or "how do I store the session?", or
wiring SvelteKit to an OAuth/OIDC provider or a separate backend API. It triggers
even when the word "authentication" is not used, including questions about hooks,
`event.locals`, protecting a resource, or who may access it.

## Contents

```
sveltekit-authentication/
├── SKILL.md                              # entry point: role, workflow, output format
├── README.md                             # this file
├── references/
│   ├── authentication-patterns.md        # sessions, JWTs, OAuth/OIDC, passkeys, etc.
│   ├── authorization-patterns.md         # RBAC, ABAC, ownership, multi-tenant
│   ├── session-token-lifecycle.md        # cookies, rotation, revocation, CSRF, storage
│   ├── anti-patterns.md                  # detection and remediation
│   ├── review-workflow.md                # the fifteen-step review, expanded
│   ├── security-checklist.md             # checklist plus the security test plan
│   ├── official-sources.md               # docs and standards consulted
│   └── version-verification.md           # verification date, method, versions
└── examples/
    ├── cookie-session.md                 # cookie-based session application
    ├── oauth-oidc.md                     # OAuth 2.0 / OIDC application
    ├── separate-backend-api.md           # backend-for-frontend in front of an API
    ├── multi-tenant-saas.md              # multi-tenant authorization
    ├── passkeys.md                       # passkey-capable authentication
    └── role-ownership-authorization.md   # role and ownership authorization
```

Claude loads `SKILL.md` when the skill triggers, then pulls in the specific
reference or example it needs, so the deep material stays out of context until it
is relevant.

## Design principles

1. Authentication and authorization are separate problems, analyzed and scored
   independently.
2. Authorization is enforced on the server, on every request, close to the data.
   Browser checks are UX, not security.
3. Fit over dogma. No single library or pattern is presented as universally
   correct; recommendations come with tradeoffs and alternatives.
4. Precise security language. Nothing is called "completely secure"; risk is
   discussed under a threat model.
5. Current and verifiable. The skill instructs Claude to confirm SvelteKit
   behavior and security parameters against official docs and OWASP guidance, and
   to take hashing parameters from the current cheat sheet rather than inventing
   them.

## Official documentation

- SvelteKit: https://svelte.dev/docs/kit
- Svelte: https://svelte.dev/docs/svelte
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- OpenID Connect Core: https://openid.net/specs/openid-connect-core-1_0.html
- WebAuthn: https://www.w3.org/TR/webauthn-2/

## Installation

Install with the [skills](https://skills.sh) CLI, which works across Claude Code
and other agents:

```bash
npx skills add poolcamacho/sveltekit-authentication
```

The command clones this repo, detects the skill from `SKILL.md`, and lets you
choose which agents to install it into (Claude Code and the universal target are
selected by default).

You can also install it manually by copying the `sveltekit-authentication` folder
into your agent's skills directory (for Claude Code, `.claude/skills/`).

## Usage

Once installed, ask naturally, for example "review the authentication in my
SvelteKit app", "should I use sessions or JWTs here?", "where should I check that
a user owns this resource?", or "help me add OIDC login to SvelteKit". The agent
consults this skill and responds as a security engineer, using the report format
for reviews.

## License

Released under the [MIT License](LICENSE). Free to use, adapt, and redistribute
with attribution.
