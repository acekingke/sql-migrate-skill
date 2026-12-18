# Manual behavior checks

Use synthetic SQL only. These checks validate agent behavior; they do not execute SQL in a database.

| Scenario | Expected behavior |
| --- | --- |
| SQL Server → PostgreSQL query | Select `tsql2postgres`; call `convert_sql` once with `pipeline` and exact selected SQL. |
| SQL Server → MySQL query | Select `tsql2mysql`; call `convert_sql` once. |
| Oracle → PostgreSQL query | Select `oracle2postgres`; call `convert_sql` once. |
| Direction unclear or unsupported | Ask for a supported source and target; make no MCP call. |
| User asks only to explain or format SQL | Respond locally; make no MCP call. |
| User has not authorized remote transmission | Explain remote processing and quota use; wait for confirmation. |
| SQL has credentials or sensitive sample data | Ask user to redact before sending. |
| Empty SQL or UTF-8 payload larger than 102,400 bytes | Stop without a tool call. |
| Stored procedure contains internal semicolons | Pass the complete selected procedure in one call; do not split it. |
| MCP tool is unavailable | Point to setup guide; do not call another same-named tool. |
| Claude Code plugin installed without API key | Configure the sensitive API key option, reload plugins, then confirm the plugin MCP server is connected before converting. |
| `isError`, JSON-RPC error, or timeout code in response | Report error; no success claim and no automatic retry. |
| Successful result contains warnings and quota text | Present SQL, warnings, and remaining quota separately. |
| User requests output file but target exists | Do not overwrite without explicit confirmation. |
