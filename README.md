# SQL Migrate Skill

[English](README.md) | [简体中文](README.zh-CN.md)

An agent skill for converting SQL dialects through the SQL Migrate MCP service. The skill identifies the conversion direction, prepares the request, and explains the result. SQL conversion is performed by the SQL Migrate service.

## Supported conversions

| Source | Target | MCP pipeline |
| --- | --- | --- |
| SQL Server T-SQL | PostgreSQL | `tsql2postgres` |
| SQL Server T-SQL | MySQL 8.x | `tsql2mysql` |
| Oracle PL/SQL | PostgreSQL | `oracle2postgres` |

MCP endpoint: <https://sql.wula.online/mcp>. Each conversion uses the signed-in account's subscription and quota. This skill does not include a conversion engine, create API keys, or provide additional quota.

## Install and connect

Install the skill in `skills/sql-migrate/`, then configure the remote MCP service separately in an MCP-compatible AI client. For instructions to create, configure, verify, and revoke an API key, see the [English API key and client setup guide](skills/sql-migrate/references/api-key-and-client-setup.md) or the [Chinese guide](skills/sql-migrate/references/api-key-setup.md).

Never add a real API key to this repository, the skill files, shared settings, screenshots, or chat. Use placeholders in published configuration examples.

## Claude Code

This repository includes a Claude Code plugin that installs the skill and connects the SQL Migrate MCP server. Add this repository as a marketplace, then install the plugin:

```text
/plugin marketplace add acekingke/sql-migrate-skill
/plugin install sql-migrate@sql-migrate
```

Enter your SQL Migrate API key when prompted. The plugin marks the key as sensitive so Claude Code masks it and stores it in its credential store. If needed, configure it later from `/plugin` under **Installed → SQL Migrate → Configure options**. See the [Claude Code setup guide](skills/sql-migrate/references/setup.md#claude-code).

Claude Code also supports the standalone `SKILL.md` in `skills/sql-migrate/`. In that setup, install the skill in `~/.claude/skills/sql-migrate/` or `.claude/skills/sql-migrate/` and configure the MCP server separately.

## Use

Invoke `$sql-migrate` in your client and specify the conversion direction, for example:

> Use $sql-migrate to convert this SQL Server query to PostgreSQL and list any warnings separately.

Before the first remote conversion, the skill explains that the selected SQL will be sent to SQL Migrate and use account quota. It asks for confirmation when remote transmission has not already been authorized. Review the converted SQL, warnings, data types, and business semantics against the target database.

## Repository layout

- `skills/sql-migrate/SKILL.md` — skill behavior and conversion workflow
- `skills/sql-migrate/agents/openai.yaml` — OpenAI/Codex UI metadata and MCP service dependency
- `.claude-plugin/` and `.mcp.json` — Claude Code plugin and bundled MCP configuration
- `skills/sql-migrate/references/setup.md` — MCP connection overview and troubleshooting
- `skills/sql-migrate/references/api-key-and-client-setup.md` — English API key guide
- `skills/sql-migrate/references/api-key-setup.md` — Chinese API key guide
- `tests/cases.md` — manual behavior checks
- `tests/fixtures/` — synthetic JSON-RPC success, warning, and error responses

## Validate

```bash
python /path/to/skill-creator/scripts/quick_validate.py skills/sql-migrate
```

See [`tests/cases.md`](tests/cases.md) for the manual test checklist. Before publishing, verify that the package contains no real API keys, user SQL, service logs, or private project source code.
