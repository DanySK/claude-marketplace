# claude-marketplace

A [Claude Code](https://code.claude.com) plugin marketplace with DanySK's agent skills.

The skills live in their own repositories as plain [Agent Skills](https://agentskills.io) (`SKILL.md` at the root), so other agents that support the standard can use them directly. This repository only adds the Claude Code packaging: each entry in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) points at a skill repository.

## Install

In Claude Code:

```
/plugin marketplace add DanySK/claude-marketplace
/plugin install action-cam-timelapse-to-story@danysk
```

or from a terminal: `claude plugin marketplace add DanySK/claude-marketplace`, then `claude plugin install action-cam-timelapse-to-story@danysk`.

## Plugins

| Plugin | What it does | Source |
|---|---|---|
| `action-cam-timelapse-to-story` | Reframes action-cam timelapses into vertical Instagram stories that follow the subject, fast-forwards empty stretches, and speeds up to a target length. | [DanySK/skill-action-cam-timelapse-to-story](https://github.com/DanySK/skill-action-cam-timelapse-to-story) |

## Adding a skill

Add an entry that points at the skill repository and declares its root as the skill:

```json
{
  "name": "<skill-name>",
  "description": "...",
  "source": { "source": "github", "repo": "DanySK/<skill-repo>" },
  "skills": ["./"]
}
```

Add `"ref": "<tag>"` (or `"sha"`) to `source` to pin a release instead of following the default branch. Plugin names must not start with `claude-` or `anthropic-`.

CI validates the manifest and installs every plugin into a scratch home to check that it exposes its skills. It also runs weekly to catch upstream changes.

## License

[GPL-3.0-or-later](LICENSE)
