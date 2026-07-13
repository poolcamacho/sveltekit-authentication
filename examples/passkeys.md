# Example: Passkey-capable Authentication (WebAuthn)

**Profile.** A SvelteKit app offering passkeys (WebAuthn) as a primary factor or a
strong second factor, alongside a fallback for users who cannot register one yet.
Passkeys are phishing-resistant because the credential is bound to the origin and
the private key never leaves the user's device or synced credential provider.

**Threat model assumed.** Phishing and credential theft (which passkeys strongly
mitigate), plus the hard problem passkeys introduce: account recovery. Design
recovery before shipping.

## Folder tree

```
app/
├── src/
│   ├── hooks.server.ts                   # resolve app session -> locals
│   ├── lib/
│   │   └── server/
│   │       ├── webauthn/
│   │       │   ├── register.ts          # generate + verify registration options
│   │       │   ├── authenticate.ts      # generate + verify auth options
│   │       │   └── rp.ts                # relying-party id/origin config
│   │       ├── auth/session.ts          # app session after successful ceremony
│   │       └── db/credentials.ts        # public keys, sign counts, per user
│   └── routes/
│       ├── register/
│       │   ├── options/+server.ts       # POST: challenge + options
│       │   └── verify/+server.ts        # POST: verify attestation, store key
│       └── login/
│           ├── options/+server.ts       # POST: challenge + allowCredentials
│           └── verify/+server.ts        # POST: verify assertion, create session
└── e2e/                                 # ceremony, wrong-origin, recovery tests
```

## Flow

1. Registration: `register/options` generates a challenge and registration options
   with the correct relying-party id and origin, stores the challenge server-side,
   and returns the options. The browser calls the WebAuthn create API.
   `register/verify` verifies the attestation with a maintained library, then
   stores the public key and initial sign count against the user.
2. Authentication: `login/options` generates a challenge and the user's
   `allowCredentials`, stores the challenge, and returns it. The browser calls the
   WebAuthn get API. `login/verify` verifies the assertion signature against the
   stored public key, checks the challenge, origin, and relying-party id, updates
   the sign count, and creates the app session.
3. The app session is a normal cookie session (see `cookie-session.md`), rotated
   on login.

## Rules

- Use a maintained WebAuthn library for the ceremonies; do not hand-roll CBOR,
  attestation, or assertion parsing.
- Verify the challenge, origin, and relying-party id server-side on both
  ceremonies. Reject on mismatch.
- Store public keys and sign counts server-side; a regressing sign count can
  signal a cloned authenticator (follow the library's guidance on handling).
- Design recovery deliberately: allow more than one passkey per account, and
  provide a recovery path (a second factor, an emailed recovery flow, or support
  intervention). Recovery is the weakest link in passkey systems.
- Offer a fallback method during rollout so users without passkey support are not
  locked out.

## Why this shape

- `server/webauthn/` isolates the ceremony logic and relying-party config in one
  reviewed, server-only place.
- Separating options and verify endpoints keeps the challenge lifecycle explicit:
  issue server-side, verify server-side.
- The passkey ceremony replaces the credential check but reuses the same app
  session, so the rest of the app is unchanged.

## Watch-outs

- Shipping passkeys with no recovery path locks users out; recovery must exist
  before launch.
- The relying-party id and origin must match the deployment exactly; a mismatch
  breaks or weakens verification.
- Verify the exact registration and authentication verification steps in the
  WebAuthn spec and the library's docs.

## Score anchor

A correct passkey implementation with server-side verification and a designed
recovery path is 8 to 9 out of 10. Deductions for hand-rolled verification,
missing origin or relying-party checks, or no recovery design.

## References
- WebAuthn (W3C): https://www.w3.org/TR/webauthn-2/
- SvelteKit endpoints: https://svelte.dev/docs/kit/routing#server
- Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
