# remote-merge-skill

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for operating the [remote-merge](https://github.com/ba0918/remote-merge) CLI — compare and merge files between local and remote servers via SSH.

## Install

```
/plugin marketplace add ba0918/remote-merge-skill
/plugin install remote-merge-skill@remote-merge-skill
```

## What it does

This skill teaches Claude how to autonomously operate the `remote-merge` CLI:

- **Discover differences** — `remote-merge status --format json`
- **Inspect diffs** — `remote-merge diff <paths> --format json`
- **Merge files** — `remote-merge merge <paths> --left local --right <server>`
- **Sync to multiple servers** — `remote-merge sync . --left local --right server1 server2`
- **Rollback** — `remote-merge rollback --target <server>`
- **Monitor TUI** — read logs, events, and state dumps

## Triggers

Claude will automatically use this skill when you mention:

- "remote-merge", "compare with server", "push to remote", "sync files"
- "check remote diff", "merge to server", "monitor TUI", "deploy changes"

## Requirements

- [remote-merge](https://github.com/ba0918/remote-merge) CLI installed
- `.remote-merge.toml` configured in your project

## License

MIT
