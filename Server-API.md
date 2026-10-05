# Server API

The server is [Nitro](https://nitro.build), which Nuxt runs internally. On Cloudflare it runs inside the Worker,
built with Nitro's `cloudflare_module` preset.

## How routes work

Nuxt registers every file in `server/api/` as an endpoint whose path matches the file path. A method suffix limits the
route to one HTTP method:

| File                        | Route               |
| --------------------------- | ------------------- |
| `server/api/ping.get.ts`    | `GET /api/ping`     |
| `server/api/login.post.ts`  | `POST /api/login`   |
| `server/api/register.post.ts` | `POST /api/register` |

Each file exports a default event handler:

```ts
// server/api/hello.get.ts
export default defineEventHandler((event) => {
  return { message: "Hello from the server" };
});
```

`defineEventHandler`, `readBody`, `createError`, and the rest of h3 are auto-imported, as is everything in
`server/utils/`.

## Endpoints

### `GET /api/ping`

A health check. It returns:

```json
{ "error": false, "message": "pong" }
```

The home page shows the message, and Playwright waits on this route to know the dev server is up.

### `POST /api/register`

Request body: `{ "email": string, "password": string, "name": string }`.

If no user has that email, it hashes the password with Argon2id and inserts a row. Either way it returns:

```json
{ "message": "<email> attempted registration" }
```

The handler sets `error` to `undefined`, and JSON serialisation drops `undefined` keys, so the field is absent.

The response is the same whether the email existed or not, so it doesn't reveal which addresses have accounts. The
handler doesn't set the required `username` column yet, so inserts fail today. See
[Authentication](Authentication) and [Known issues](Known-Issues).

### `POST /api/login`

Request body: `{ "email": string, "password": string }`.

It looks the user up by email and verifies the password against the stored Argon2 hash. It returns
`{ "error": false, "message": "<email> logged in" }` on success, or `{ "error": true, "message": "<email> failed login" }`
otherwise. It doesn't start a session yet.

## The `ApiResponse` type

Every endpoint returns this shape, defined in `shared/types.ts`:

```ts
export type ApiResponse = {
  error: boolean | undefined;
  message: string;
};
```

Import it with `import type { ApiResponse } from "~~/shared/types";`.

## Talking to the database

Call `useDB(event)` to get a Drizzle client bound to the request's D1 database:

```ts
import { users } from "#server/database/schema";
import { eq } from "drizzle-orm";

export default defineEventHandler(async (event) => {
  const db = useDB(event);
  const body = await readBody(event);
  return await db.select().from(users).where(eq(users.email, body.email));
});
```

`useDB` lives in `server/utils/db.ts` and is auto-imported. It reads the `DB` binding from
`event.context.cloudflare.env`. `shared/cloudflare.d.ts` types that context, using the `Env` interface Wrangler
generates. See [Database](Database) for the schema.

## Shared code

Anything in `shared/utils/` is auto-imported in the app, during server-side rendering, and in Nitro. Today that's one
helper, `capitalize(str)`, in `shared/utils/format.ts`. Put types both sides need in `shared/types.ts`.

## Bindings available to the server

| Binding               | Type                    | Purpose                              |
| --------------------- | ----------------------- | ------------------------------------ |
| `DB`                  | `D1Database`            | The environment's D1 database        |
| `ASSETS`              | `Fetcher`               | Static assets from `.output/public/` |
| `IMAGES`              | `ImagesBinding`         | Cloudflare Images                    |
| `CF_VERSION_METADATA` | `WorkerVersionMetadata` | The running Worker version's ID and tag |
| `NUXT_SESSION_PASSWORD` | `string` (secret)     | Session cookie key for `nuxt-auth-utils` |

Use `pnpm run dev` during development so Nitro's Cloudflare dev preset emulates these bindings. A plain Vite or Node
server doesn't provide them.
