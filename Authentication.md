# Authentication

Accounts are a work in progress. Registration and login exist as API routes with forms in front of them, but nothing
creates a session yet, and no page is protected.

## What exists

```mermaid
sequenceDiagram
    participant Browser
    participant API as Nitro API
    participant D1
    Browser->>API: POST /api/register {email, name, password}
    API->>D1: SELECT user by email
    alt no such user
        API->>API: Argon2id hash
        API->>D1: INSERT user
    end
    API-->>Browser: "<email> attempted registration"
    Browser->>API: POST /api/login {email, password}
    API->>D1: SELECT user by email
    API->>API: argon2Verify
    API-->>Browser: logged in / failed login
```

- **Forms:** `/register` and `/login` post JSON with `$fetch` and log the response to the console.
- **Hashing:** `server/api/register.post.ts` hashes passwords with Argon2id from `hash-wasm`, which runs as WebAssembly
  and so works inside a Worker.
- **Verification:** `server/api/login.post.ts` checks the password with `argon2Verify` against the stored hash.
- **Sessions:** `nuxt-auth-utils` is installed and enabled in `nuxt.config.ts`, and its `NUXT_SESSION_PASSWORD` secret is
  configured, but no handler calls it yet.

## Hash parameters

| Parameter     | Value                          |
| ------------- | ------------------------------ |
| Algorithm     | Argon2id                       |
| Salt          | 16 random bytes from `crypto.getRandomValues` |
| Iterations    | 256                            |
| Memory        | 2^16 KiB (64 MiB)              |
| Parallelism   | 1                              |
| Hash length   | 32 bytes                       |
| Output        | Encoded string, which carries the parameters and salt |

Because the stored string encodes its own parameters, you can change them later without breaking existing hashes:
`argon2Verify` reads them back from each hash.

Watch the Worker CPU limits if you raise the memory or iteration count. Hashing runs on every registration and every
login.

## What's missing

These gaps need closing before accounts are usable:

1. **`username` isn't set on insert.** The `users` table requires a unique `username`, but the register form and handler
   don't send one, so every insert fails.
2. **No session.** On success, the login handler must call `setUserSession(event, { user })` from `nuxt-auth-utils`,
   and a logout route must call `clearUserSession(event)`.
3. **No route protection.** Server routes can use `requireUserSession(event)`, and pages can read state with the
   `useUserSession()` composable.
4. **No input validation.** Both handlers trust `readBody` blindly. Validate the body, for example, with
   `readValidatedBody`, and return proper HTTP status codes.
5. **Feedback in the UI.** Both forms only log to the console.

[Known issues](Known-Issues) tracks these alongside the schema problems.

## Related pages

- [Server API](Server-API) for the endpoint contracts.
- [Database](Database#users) for the `users` table.
- [Environment variables](Environment-Variables#worker-secrets) for `NUXT_SESSION_PASSWORD`.
