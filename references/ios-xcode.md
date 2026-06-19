# iOS / Xcode version bump

## Canonical files

- `*.xcodeproj/project.pbxproj` — primary source of truth

## Fields to update

For the **main app target** (Debug + Release build configurations that ship the app):

- `MARKETING_VERSION` → new semver (user-facing, maps to `CFBundleShortVersionString`)
- `CURRENT_PROJECT_VERSION` → new semver **unless** the user explicitly wants separate build numbers; many projects mirror marketing version in both fields

## Do not change

- Test targets (`*Tests`, `*UITests`) unless they were explicitly versioned to match the app before
- `Info.plist` version keys when Xcode generates them from build settings

## Runtime version

`CFBundleShortVersionString` comes from `MARKETING_VERSION` at build time. Do not duplicate the marketing string in Swift unless `rg` finds an intentional hardcoded reference in docs or constants.

## Find current version

```bash
rg 'MARKETING_VERSION' --glob '*.pbxproj'
```

Identify the lines belonging to the main app target (not test targets).

## Sanity build

```bash
xcodebuild -project Path/To/App.xcodeproj \
  -scheme SchemeName \
  -destination 'generic/platform=iOS Simulator' \
  build
```

Adjust `-project`, `-scheme`, and paths to match the repo.

## README pattern (common in iOS repos)

- Title: `# AppName vX.Y.Z`
- `## Version History` with `### vX.Y.Z (Current)` at top
