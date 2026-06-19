---
name: publish-new-version
description: >-
  Bumps semver in canonical project files, updates changelog/README, scans for
  stale version literals, runs optional build/test, and git commit/push. Use when
  the user says publish new version, release, bump version, tag app version, or
  ship a release.
compatibility: Requires git and shell access. Optional xcodebuild, npm, or pytest.
license: MIT
metadata:
  author: carrick87
  version: "1.0.0"
---

# Publish new version

## Goal

Produce a consistent release bump: matching **semver** everywhere it matters, a **changelog entry**, scan for stale references, optional build/test, then **commit + push** to the user's GitHub repo.

## Preconditions (ask before proceeding)

1. **Version**: Confirm exact new version (`MAJOR.MINOR.PATCH`) and release-notes bullets. If the user says only "patch", "minor", or "major", compute the next version from the canonical source (step 1).
2. **GitHub repo**: If the user did **not** provide a GitHub repo URL or `owner/repo` shorthand, ask:

   > Which GitHub repo should I push to? (e.g. `https://github.com/owner/repo` or `owner/repo`)

   **Do not push** until the user answers.

## Steps (execute in order)

### 1) Detect canonical version source

Scan the repo root and pick the **first** match:

| Signal | Reference |
|--------|-----------|
| `*.xcodeproj/project.pbxproj` | [references/ios-xcode.md](references/ios-xcode.md) |
| `package.json` with `"version"` | [references/node-javascript.md](references/node-javascript.md) |
| `pyproject.toml`, `setup.cfg`, or `setup.py` | [references/python.md](references/python.md) |
| `Cargo.toml` `[package].version` | Bump `version` in `Cargo.toml` |
| `VERSION` or `version.txt` | Bump the file contents |
| `build.gradle` / `build.gradle.kts` | Bump `versionName` / `version` for the main app module |

Read the linked reference file for stack-specific bump rules. Record the **old** version string before editing.

### 2) Bump version

Update all canonical locations for the detected stack. Rules of thumb:

- Update **marketing/user-facing** version fields for the main app/package only.
- Do **not** change test-target or fixture versions unless they explicitly mirror the shipped app.
- Prefer one source of truth (e.g. Xcode `MARKETING_VERSION` drives `CFBundleShortVersionString`) — avoid duplicate hardcoding in source when the build system already injects the version.

### 3) Changelog / README

Update documentation with release notes:

- If `README.md` has **`## Version History`**: insert **`### vX.Y.Z (Current)`** at the top with concrete bullets (from conversation or staging diff); demote prior `(Current)` sections to plain `###`.
- If the README title or footer embeds a version (e.g. `# MyApp v1.2.3`), update those strings.
- If `CHANGELOG.md` exists (Keep a Changelog style), add an `[X.Y.Z]` section at the top.
- Otherwise create or update whichever changelog file the repo already uses.

### 4) Repo alignment

Run `rg` for the **old** version literal across the repo. Fix stray references in `*.md`, `*.swift`, `*.sql`, `*.json`, `*.ts`, etc. that represent the "current release" in docs or seed data. Skip lockfiles and generated artifacts unless the user asks.

For backend seed SQL or setup docs with example `app_versions` rows, see [references/server-version-gates.md](references/server-version-gates.md).

### 5) Server version gates (reminder only)

If the project has a server-side version registry (Supabase `app_versions`, API version table, etc.), remind the user in the completion message that a new row may be required. Do **not** write to production databases unless the user explicitly asks and credentials are available.

### 6) Sanity check

When feasible, run a platform build or test from the reference file:

- iOS: `xcodebuild` (see [references/ios-xcode.md](references/ios-xcode.md))
- Node: `npm test` or `npm run build`
- Python: `pytest` or the project's test command

Skip if the environment lacks the toolchain; note that in the completion message.

### 7) Git — resolve remote, commit, push

#### Remote resolution

1. If the user named a repo, accept `https://github.com/owner/repo`, `git@github.com:owner/repo.git`, or `owner/repo`.
2. If `origin` already points at GitHub and the user did not name a different repo, confirm: "Push to existing `origin` (`<url>`)?" unless their answer already matches.
3. If `origin` is missing or points elsewhere, add or update it:

   ```bash
   git remote -v
   git remote add origin https://github.com/OWNER/REPO.git   # or set-url
   ```

4. Push the current branch: `git push -u origin HEAD` on first push to that remote; otherwise `git push origin HEAD`.

Resolve push/auth failures (`gh auth login`, PAT, SSH) without asking the user to run commands manually when the environment supports it.

#### Commit workflow

From repo root:

```bash
git status
git add -A
git commit -m "Release vX.Y.Z"
git push -u origin HEAD   # or git push origin HEAD
```

Use release-note bullets in the commit body when helpful.

## What counts as "all places"

**Minimum**: canonical version file(s) for the detected stack + changelog/README.

**Also**: `rg` the previous version literal and fix user-facing doc/seed references tied to the current release.

## Completion message

Summarize:

- New version and files changed
- Push target (`origin` URL and branch)
- Build/test result (pass / skip / fail)
- Reminder about server version registry if applicable
