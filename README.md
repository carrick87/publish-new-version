# publish-new-version

**AI agent skill to bump semver, update changelogs, and ship releases to GitHub — for Cursor, Claude Code, Codex, and any [Agent Skills](https://agentskills.io/specification) compatible tool.**

Automate version bumps across **iOS/Xcode**, **Node.js**, and **Python** projects. One `SKILL.md` workflow: detect canonical version files → update README/CHANGELOG → scan stale references → optional build/test → `git commit` + `git push`.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-6366f1)](https://agentskills.io/specification)
[![Cursor](https://img.shields.io/badge/Cursor-compatible-000000)](https://cursor.com)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-d97757)](https://code.claude.com)
[![Codex](https://img.shields.io/badge/OpenAI%20Codex-compatible-412991)](https://developers.openai.com/codex)

---

## Why use this skill?

Releasing a new app or package version is repetitive and error-prone:

- Version strings drift between `package.json`, `project.pbxproj`, and `README.md`
- Changelog entries get forgotten
- Old semver literals hide in docs and SQL seeds
- Push target is ambiguous in multi-remote repos

**publish-new-version** teaches your AI coding agent a repeatable release workflow so you say *"publish v2.1.0"* and it handles the rest — including asking for your **GitHub repo URL** when you don't specify one.

---

## Supported AI tools

| Tool | Personal install | Project install |
|------|------------------|-----------------|
| **[Cursor](https://cursor.com)** | `~/.cursor/skills/publish-new-version/` | `.cursor/skills/publish-new-version/` |
| **[Claude Code](https://code.claude.com)** | `~/.claude/skills/publish-new-version/` | `.claude/skills/publish-new-version/` |
| **[OpenAI Codex](https://developers.openai.com/codex)** | `~/.codex/skills/publish-new-version/` | — |
| **GitHub Copilot, Windsurf, Gemini CLI** | Copy to your agent's skills directory | Same |

Follows the open **[Agent Skills standard](https://agentskills.io/specification)** (`SKILL.md` + optional `references/`). Write once, use across 30+ AI coding agents.

---

## Supported project types

| Stack | Canonical version source | Reference |
|-------|--------------------------|-----------|
| **iOS / Swift / Xcode** | `MARKETING_VERSION`, `CURRENT_PROJECT_VERSION` in `project.pbxproj` | [references/ios-xcode.md](references/ios-xcode.md) |
| **Node.js / npm / Expo** | `package.json` `version` | [references/node-javascript.md](references/node-javascript.md) |
| **Python / Poetry / Hatch** | `pyproject.toml`, `setup.cfg` | [references/python.md](references/python.md) |
| **Rust** | `Cargo.toml` `[package].version` | Built into `SKILL.md` |
| **Android** | `build.gradle` `versionName` | Built into `SKILL.md` |

Also handles server-side **version gate** reminders (Supabase `app_versions`, API allowlists): [references/server-version-gates.md](references/server-version-gates.md).

---

## Quick install

### Cursor

```bash
git clone https://github.com/carrick87/publish-new-version.git ~/.cursor/skills/publish-new-version
```

### Claude Code

```bash
git clone https://github.com/carrick87/publish-new-version.git ~/.claude/skills/publish-new-version
```

### OpenAI Codex

```bash
git clone https://github.com/carrick87/publish-new-version.git ~/.codex/skills/publish-new-version
```

Enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

Restart your agent after installing.

---

## Usage — example prompts

Trigger the skill with natural language:

```
publish new version 2.1.0
```

```
bump patch version and push to github.com/myorg/myapp
```

```
release v1.0.0 — add changelog for the auth refactor
```

```
ship a minor version release
```

### What the agent does

1. **Confirms** semver (`MAJOR.MINOR.PATCH`) and release notes (asks if missing)
2. **Asks for GitHub repo** if you didn't provide one (`https://github.com/owner/repo` or `owner/repo`)
3. **Detects** project type and bumps version in all canonical files
4. **Updates** `README.md` Version History, `CHANGELOG.md`, or title/footer version strings
5. **Scans** (`rg`) for stale old-version literals in docs, SQL, and config
6. **Runs** optional sanity build (`xcodebuild`, `npm test`, `pytest`)
7. **Commits** and **pushes** to your confirmed GitHub remote

---

## How it works

```
User request → Confirm version & notes → GitHub repo? → Detect stack
    → Bump semver → Update changelog → Scan repo → Build/test → git push
```

Progressive disclosure keeps context lean:

```
publish-new-version/
├── SKILL.md                    # Main release workflow
└── references/
    ├── ios-xcode.md            # Xcode / SwiftUI / UIKit
    ├── node-javascript.md      # npm / React / Expo
    ├── python.md               # pyproject.toml / Poetry
    └── server-version-gates.md # Supabase / API version tables
```

---

## Keywords

`agent-skills` · `cursor-skills` · `claude-code-skills` · `codex-skills` · `semver` · `version-bump` · `release-automation` · `changelog` · `git-push` · `ios-release` · `xcode-version` · `npm-version` · `python-release` · `SKILL.md` · `ai-coding-agent` · `developer-tools`

> **Tip for repo maintainers:** Add these as [GitHub Topics](https://github.com/carrick87/publish-new-version/settings) on the repository: `agent-skills`, `cursor`, `claude-code`, `codex`, `semver`, `release-automation`, `skill-md`, `ai-agent`, `developer-tools`, `changelog`.

---

## Related projects

- [Agent Skills specification](https://agentskills.io/specification) — open standard for `SKILL.md`
- [awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) — curated community skill list
- [Anthropic skills](https://github.com/anthropics/skills) — official Agent Skills examples

---

## Contributing

Found a bug or want support for another stack (Flutter, Go modules, etc.)?

1. [Fork](https://github.com/carrick87/publish-new-version/fork) this repo
2. Add or update a file under `references/`
3. Open a pull request

Issues and feature requests welcome on [GitHub Issues](https://github.com/carrick87/publish-new-version/issues).

---

## Star this repo

If this skill saved you time on release day, consider **starring** ⭐ the repo — it helps other developers discover agent skills for version management and release automation.

---

## License

[MIT](LICENSE) — free to use, fork, and adapt.
