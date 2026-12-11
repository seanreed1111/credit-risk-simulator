# Claude Code setup

Files for coding agents working on the credit desk simulator. They sit at the repo root and assume the
spec is at `docs/intent.md`.

| File | What it does |
|---|---|
| `CLAUDE.md` | Project conventions: Protocols in `ports.py`, fakes and tests for every adapter, LangGraph only in `agents/`, ground truth kept independent, commands, evals from recordings, when to use Logfire |
| `.claude/skills/add-adapter/SKILL.md` | New implementation of a Protocol, or a new Protocol, end to end |
| `.claude/skills/add-event-type/SKILL.md` | New news event type in every place it must appear, plus a completeness test |
| `.claude/skills/debug-from-log/SKILL.md` | From a structlog error line to the failing node via strict replay and diff |
| `.mcp.json` | Registers Logfire's remote MCP server as `logfire` |
| `.claude/settings.json` | Lets the agent use Logfire's read-only query tools without asking; every other Logfire tool still asks |

## Logfire MCP server

Per Logfire's docs (checked 2026-12-11), the MCP server is remote and hosted by Pydantic, over HTTP:
`https://logfire-us.pydantic.dev/mcp` (US) or `https://logfire-eu.pydantic.dev/mcp` (EU). The older
local `logfire-mcp` stdio package is archived and no longer updated, so it isn't used here.

Source: https://pydantic.dev/docs/logfire/guides/mcp-server/

`.mcp.json` uses the docs' API-key form, which also works in sandboxes and CI with no browser:

1. In Logfire, create an API key with the `project:read` scope only. The server also exposes tools that
   create and delete dashboards, alerts and managed variables; a read-only key keeps an agent from using them.
2. `export LOGFIRE_MCP_TOKEN=<key>` in the shell that starts Claude Code. Never commit the key.
3. If your Logfire data is in the EU region, change the URL in `.mcp.json`.

If you'd rather sign in through the browser (OAuth, the docs' default), remove the `headers` block and run:

```bash
claude mcp login logfire
```

or skip `.mcp.json` and install the plugin the docs recommend:

```bash
claude plugin install logfire@claude-plugins-official
claude mcp login plugin:logfire:logfire
```

The plugin registers the server under a different name, so the allow-list in `.claude/settings.json`
won't match it; you'll be asked before each query instead.

## Names these files assume that intent.md doesn't fix yet

- Registries in the completeness test (`taxonomy.EVENT_TYPES`, `taxonomy.FAMILY_OF`, `rules.RULES`,
  `templates.TEMPLATES`, `simulated.DISTRIBUTIONS`) and the `tests/rules/`, `tests/adapters/`,
  `tests/fixtures/` folders.
- Where the hand-labelled rules set and the extraction set are stored, and the rule-card generator.
- `credsim replay` printing or writing a new run id that `credsim diff` can compare against the original.
