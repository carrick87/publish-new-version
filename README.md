# publish-new-version

Agent skill for releasing a new semver: bump canonical version files, update changelog/README, scan for stale version literals, optional build/test, and git commit + push.

Works with [Cursor](https://cursor.com), [Claude Code](https://code.claude.com), [OpenAI Codex](https://developers.openai.com/codex), and any agent that supports the [Agent Skills](https://agentskills.io/specification) standard.

## Install

Clone or copy this repo into your agent's skills directory:

| Tool | Personal (all projects) | Project (repo-specific) |
|------|-------------------------|-------------------------|
| **Cursor** | `~/.cursor/skills/publish-new-version/` | `.cursor/skills/publish-new-version/` |
| **Claude Code** | `~/.claude/skills/publish-new-version/` | `.claude/skills/publish-new-version/` |
| **Codex** | `~/.codex/skills/publish-new-version/` | — |

```bash
# Example: install for Cursor (personal)
git clone https://github.com/carrick87/publish-new-version.git ~/.cursor/skills/publish-new-version
```

### Codex

Enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

Restart Codex after installing. Invoke with natural language or `/skills` / `$publish-new-version`.

## Usage

Trigger phrases:

- "publish new version"
- "release v2.0.0"
- "bump patch version"
- "ship a release"

The agent will:

1. Confirm the new semver and release notes (asks if missing)
2. **Ask for a GitHub repo URL** if you did not specify one (`https://github.com/owner/repo` or `owner/repo`)
3. Detect project type (iOS, Node, Python, etc.) and bump version everywhere canonical
4. Update changelog / README
5. Scan for stale version references
6. Run optional build/test
7. Commit and push to the confirmed GitHub remote

## Structure

```
publish-new-version/
├── SKILL.md              # Main workflow
├── README.md
└── references/
    ├── ios-xcode.md
    ├── node-javascript.md
    ├── python.md
    └── server-version-gates.md
```

## License

MIT
