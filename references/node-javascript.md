# Node / JavaScript version bump

## Canonical file

- `package.json` → `"version": "X.Y.Z"`

## Also check when present

| File | Field |
|------|-------|
| `package-lock.json` | top-level `"version"` (npm may rewrite on install) |
| `lerna.json` | `"version"` |
| Workspace packages | each `packages/*/package.json` if versioned independently |
| `app.json` (Expo) | `"version"` and optionally `expo.ios.buildNumber` / `expo.android.versionCode` |
| React Native `Info.plist` / `build.gradle` | if not driven solely by Expo autolinking |

Prefer bumping `package.json` first; run `npm install` only if lockfile version must stay in sync and the user expects it.

## Find current version

```bash
node -p "require('./package.json').version"
```

## Sanity check

```bash
npm test
# or
npm run build
```

Use `pnpm` / `yarn` equivalents if the repo uses those (check lockfile: `pnpm-lock.yaml`, `yarn.lock`).

## Changelog

Many Node projects use `CHANGELOG.md` (Keep a Changelog) instead of README version history. Follow whichever pattern the repo already uses.
