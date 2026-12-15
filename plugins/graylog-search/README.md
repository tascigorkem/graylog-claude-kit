# graylog-search

A Claude Code plugin for searching Graylog: the `graylog-search` CLI, the `graylog` skill and the
`graylog-investigator` agent. Search, count and trace your logs, or let Claude investigate them.

## Install

```text
/plugin marketplace add tascigorkem/graylog-claude-kit
/plugin install graylog-search@graylog-claude-kit
```

## Configure

```bash
export GRAYLOG_HOST=graylog.example.com
export GRAYLOG_STREAM=0123456789abcdef01234567   # optional
```

Then add credentials: `GRAYLOG_TOKEN`, or a token or password file in `~/.config/graylog-search/`.
Check with `graylog-search --diagnose`.

## Use

- Ask Claude about your logs in plain language, or run `/graylog-search:graylog <question>`.
- For multi-query investigations: "Use graylog-investigator: …", with the ids and time window.

## What's inside

| Path | Part |
| --- | --- |
| `bin/graylog-search` | CLI wrapper, on Claude's `PATH` while the plugin is enabled |
| `skills/graylog/` | The skill and the Python implementation (`scripts/graylog_search.py`) |
| `agents/graylog-investigator.md` | The read-only investigator subagent |

Full documentation, including using the CLI in your own terminal and customising the skill:
https://github.com/tascigorkem/graylog-claude-kit

## What it runs, sends and stores

- **Runs:** `bin/graylog-search` is a POSIX `sh` wrapper that runs the bundled
  `graylog_search.py` with your system `python3`. The script uses only the Python standard
  library. The plugin installs and downloads nothing, and has no hooks or MCP servers.
- **Sends:** requests go only to the one Graylog server you configure (`GRAYLOG_HOST` or `-H`),
  over HTTPS unless you give an `http://` address. Your credentials go only to that server. There
  is no telemetry, analytics or update check, and nothing is sent anywhere else.
- **Reads:** the `GRAYLOG_*` environment variables, and token or credential files in
  `~/.config/graylog-search/` (or `$GRAYLOG_CONFIG_DIR`).
- **Writes:** nothing on your disk, except that `--create-token` saves the new token in that
  folder with mode 600. Nothing on the Graylog server is changed: the CLI searches, reads your
  own user record, and can create or list API tokens on your own account.
- **Personal data:** the plugin stores no log data. Log lines the CLI returns to Claude become
  part of your Claude session. Production logs can contain personal data, so make sure your
  organisation's AI and data policies allow that before pointing it at production.

## License

Apache License 2.0; see `LICENSE` and `NOTICE`. Graylog is a trademark of Graylog, Inc. This
project is not affiliated with or endorsed by Graylog, Inc.
