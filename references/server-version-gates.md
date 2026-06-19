# Server version gates

Some apps validate the client version against a server-side registry. Bumping the client without updating the server can cause "unknown version" errors or forced-update prompts.

## Common patterns

| Backend | Typical table / API | Action after client release |
|---------|---------------------|----------------------------|
| Supabase / Postgres | `app_versions` (`version`, `is_signed`, `force_update`, `min_required_version`) | Insert new row for `X.Y.Z` |
| Custom API | `/api/version` or config document | Add version to allowlist |
| App stores | Store Connect / Play Console | Separate store submission — not covered by git push |

## What the agent should do

1. **Detect**: `rg` for `app_versions`, `min_required_version`, `is_signed`, or similar in `*.sql`, `*.md`, migrations, and setup docs.
2. **Update docs/seeds**: If SQL seed files document example `INSERT INTO app_versions` rows representing the "current" release, update those examples to `X.Y.Z`.
3. **Remind**: In the completion message, tell the user to insert the production row if the app uses server-side version gating.

## What the agent should NOT do

- Write to production databases unless the user explicitly requests it and credentials are available.
- Assume RLS or permissions allow anonymous inserts.

## Example reminder text

> The app may use server-side version checks. If you maintain an `app_versions` table (e.g. Supabase), add a row for **vX.Y.Z** and set `is_signed` / `min_required_version` as needed.
