# Connect to SQL Migrate MCP

The Skill contains no API key. Configure the MCP server in the AI client you use, then provide the key through that client's local secret or environment-variable facility. Do not commit a real key, put it in a shared settings file, or paste it into a chat.

## Server details

- URL: `https://sql.wula.online/mcp`
- Transport: Streamable HTTP
- Authentication: `Authorization: Bearer <SQL Migrate API key>`
- Tool expected after connecting: `convert_sql`
- Tool arguments: `pipeline` and `sql`

Create an API key from the “Connect an AI client” area after signing in at [SQL Migrate](https://sql.wula.online/). The key uses the same account quota and subscription as the website. The complete value is shown only once. Follow [api-key-setup.md](api-key-setup.md) or [api-key-and-client-setup.md](api-key-and-client-setup.md) for the full create, configure, verify, and revoke workflow.

The following illustrates the server fields only. Replace the placeholder using the client's secure local configuration mechanism; never publish a real key in this file.

```json
{
  "mcpServers": {
    "sql-migrate": {
      "type": "http",
      "url": "https://sql.wula.online/mcp",
      "headers": {
        "Authorization": "Bearer <SQL_MIGRATE_API_KEY>"
      }
    }
  }
}
```

Client configuration formats vary. Follow your client's documentation for adding a remote Streamable HTTP MCP server and storing authorization headers securely. After restarting or reconnecting, verify that `convert_sql` is listed. A successful Skill installation alone does not prove the MCP connection or authentication works.

## Troubleshooting

- **No `convert_sql` tool:** check URL and Streamable HTTP support, then reconnect the client.
- **`INVALID_API_KEY`:** update the local key; do not paste it into a conversation. Check that the key is active in the SQL Migrate account.
- **Quota error:** check current account limits on the website. Installing this Skill does not change them.
- **`PARSER_TIMEOUT` or conversion error:** report the code and diagnostic ID if returned. Do not retry automatically; shorten or simplify the input only after the user agrees.
- **Browser returns 405:** the MCP URL is a POST endpoint, not a page to open in a browser.

For service behavior and limits, see the public product site and the MCP tool description returned by the server.
