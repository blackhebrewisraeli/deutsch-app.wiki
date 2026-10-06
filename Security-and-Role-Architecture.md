# Security & Role Architecture

This page is the one `.env.example` points at. If you are here because of that
comment, the short version is: **never put a cloud service-role key in a local
environment file.**

## The key boundary

Three credentials, three very different blast radii.

| Credential                  | Scope                       | Ships in the browser bundle? | What it can do                        |
| --------------------------- | --------------------------- | ---------------------------- | -------------------------------------- |
| `VITE_SUPABASE_ANON_KEY`    | Public by design            | **Yes**                      | Only what RLS policies allow           |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side only            | **Never**                    | **Bypasses RLS completely**            |
| `ANTHROPIC_API_KEY`         | Server-side only            | **Never**                    | Spends money against the account       |

The anon key being public is not a leak — it is the design. RLS is the guard,
not the key's secrecy.

The service-role key is the opposite. It bypasses row-level security entirely,
so a production value sitting in a local `.env` would give local development
unrestricted read **and write** access to real learner data. That is the
boundary this page exists to state. Local development points at the local Docker
stack (`http://127.0.0.1:54321`) and uses the local service-role key printed by
`supabase status -o env` — a published, machine-identical value that only ever
authenticates against `127.0.0.1`.

Production and Preview read their own values from Vercel. **There is
deliberately no Development-scope entry for them.**

### A Vercel env var cannot be both Sensitive and pullable

This one cost 75 days of exposure. A Vercel environment variable marked
*Sensitive* cannot be read back by `vercel env pull`, and a variable that *can*
be pulled is readable by anyone with project access. Wanting both is how a
production service-role key ended up sitting in Development scope, readable
back, for two and a half months.

The rule that came out of it: **never create a Development-scope entry for a
secret.** If local code needs one, it points at the local stack instead.

Two related traps:

- **Never echo a secret to test whether it is set.** `${VAR:-UNSET}` prints the
  *value* when the variable is set — that is what `:-` means. Test presence with
  something that cannot print it: `node -e 'process.env.X ? "SET" : "UNSET"'`.
- **`Boolean(key)` proves populated, not correct.** A check that the variable
  exists says nothing about whether it is the right key.

And editing a key out of a file does not remove it from git history. A committed
secret is a rotated secret.

## Row Level Security

Every user-owned table has RLS enabled, enforced by an `ensure_rls` event
trigger so a new table cannot quietly ship without it.

RLS is verified by an **adversarial test suite** that attacks real PostgREST
endpoints rather than mocking the database — as anonymous users, as owners, and
as non-owners — covering cross-user reads, writes, updates, deletes, and
avatar-object ownership.

```bash
npm run test:rls   # needs Docker + `supabase start`
```

Source:
[`supabase/tests/rls/`](https://github.com/blackhebrewisraeli/deutsch-app/tree/main/supabase/tests/rls).
It is intentionally excluded from `npm test` and the pre-commit hook, because it
needs a running database.

**RLS is not the deletion mechanism.** It governs what a request may see and
change; it does not delete anything. Account deletion is an explicit server-side
path, and a half-deleted account is a real failure mode that was fixed rather
than assumed away.

Supabase's advisors are **live, not cached**. A lint that does not clear means
the change did not take — explaining it away as cache lag once nearly buried a
production auth regression where anonymous sign-ins had been silently
re-enabled.

## The AI boundary

AI powers conversation, custom deck generation, and B1 meaning-aware grading.
Deterministic exercises stay deterministic: vocabulary, A1 tiles, and A2 blanks
never call a model just to check an answer.

The browser calls only versioned, same-origin endpoints:

```text
React client
   └── /api/v1/ai/{chat,grade,deck}
          ├── origin validation
          ├── request schema validation
          ├── abuse rate limiting
          ├── tier resolution, model clamp, and daily quota accounting
          └── Anthropic API (server-side key only)
```

The Anthropic key never enters the Vite bundle. Abuse limiting and product quota
accounting are separate controls: burst protection runs first, then an atomic
Postgres RPC accounts daily access and clamps the requested model to the
server-resolved entitlement. The quota mode can be `off`, `shadow`, or `enforce`;
when the quota store is unavailable, the server falls back to a bounded guest
allowance rather than unlimited spend or a total AI outage.

## The avatar pipeline

Ordered deliberately, and the order is the security property:

1. The client validates and **re-encodes the image as WebP through a canvas**.
2. It uploads to a random, user-owned path in Supabase Storage.
3. The profile API records the new path.
4. The previous object is removed on a best-effort basis.

**Step 1 is not about file size.** The avatars bucket is *public*. Re-drawing
the bitmap through a canvas is how the EXIF block is discarded — and a phone
photo's EXIF carries GPS coordinates, so uploading a picked file unmodified
would publish where the learner was standing. Re-encoding also means anything
smuggled alongside the image data, such as a polyglot file or a trailing
payload, does not survive the trip.

The random second path segment is not decoration either: with a public bucket, a
guessable path is an enumerable one. Storage policies restrict writes and
deletes to the authenticated user's own folder. When no image exists, a
deterministic identicon provides a stable, zero-storage fallback.

## Re-authentication gates need `amr`, not `iat`

For sensitive operations, "how recently did this human actually sign in?" cannot
be answered with `iat`. That claim is reissued on every token refresh, so a
session stolen weeks ago looks minutes old.

`amr[].timestamp` is the only claim that records when the human genuinely
authenticated. The gate reads that, and **fails closed when it is absent**.

## Authentication is passwordless, by design

Email codes or links, Google OAuth, GitHub OAuth, and Apple OAuth (where their
build flags are enabled) all produce the same Supabase session. There is no
password anywhere in the app — not hashed, not stored, not accepted. Adding one
is a standalone epic with its own security review, not a settings line item.

Account creation also records the accepted Privacy Policy and Terms versions.
Sensitive account deletion requires a recent human sign-in, and Apple accounts
revoke their Apple refresh token before local or server data is erased.

## Reporting a vulnerability

Please open a private security advisory on the repository rather than a public
issue.
