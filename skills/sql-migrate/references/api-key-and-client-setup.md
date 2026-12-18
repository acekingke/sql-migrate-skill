# SQL Migrate API Key and Client Setup

This guide explains how to create an SQL Migrate MCP API key, configure an AI client, verify the connection, and revoke a key. Treat an API key like an account credential: anyone who has it can use the account's MCP conversion quota.

## 1. Create an API key

1. Open [SQL Migrate](https://sql.wula.online/) and sign in.
2. Scroll to **Connect an AI client** near the bottom of the page.
3. Enter a recognizable device or client label in **Key name**, such as `Codex-Mac` or `Claude-Code`. This is only a label; it does not change permissions or quota.
4. Select **Create API key**.
5. Copy the full key while it is shown and save it in the AI client's local secure configuration. The full value is displayed only once. If you lose it, revoke that key and create another.

All keys use the same account subscription and quota. Creating separate keys for separate clients makes it easier to identify and revoke an individual connection.

## 2. Add the MCP server to your AI client

Add a remote HTTP / Streamable HTTP MCP server in the client's MCP settings:

- Server name: `sql-migrate`
- URL: `https://sql.wula.online/mcp`
- Request header: `Authorization: Bearer <your API key>`
- Expected tool: `convert_sql`

The generic configuration shape is shown below. Client configuration formats vary. Use the client's secure secret store or environment-variable feature when available.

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

Never commit a real key to Git, put it in this Skill, paste it into a chat, or add it to shared settings. If the client only supports a local configuration file with a literal header value, keep the file outside project repositories, restrict access to it, and do not sync it to a public or shared cloud drive.

Save the configuration, then restart or reconnect the MCP server. The client should discover `convert_sql`. Installing this Skill alone does not confirm that the MCP server is connected or that the key is valid.

## 3. Verify the connection and run a test

1. First confirm that the client reports the server as connected and lists `convert_sql`. Initialization and tool discovery do not run a conversion.
2. For an end-to-end test, use synthetic SQL with no sensitive data, for example:

   ```sql
   SELECT TOP 1 id FROM dbo.users ORDER BY id;
   ```

3. Request SQL Server → PostgreSQL conversion. Each successful call consumes one conversion from the account quota. Check the remaining daily and monthly quota first, and disable automatic retries for the test.
4. The expected converted SQL is:

   ```sql
   SELECT id FROM dbo.users ORDER BY id LIMIT 1;
   ```

5. Review warnings and quota information in the response. Validate converted SQL in the target database before using it.

## 4. Rotate or revoke a key

If a key is exposed or no longer needed:

1. Sign in to SQL Migrate and find the key in the **Connect an AI client** section.
2. Select **Revoke** next to the key and confirm. Clients using that key will no longer authenticate.
3. If the client still needs access, create a replacement key, update the client's local secure configuration, and reconnect.
4. Confirm that `convert_sql` is available with the replacement key. A revoked key cannot be restored.

## 5. Troubleshooting

- **The full key is no longer visible:** it is shown only at creation. Create a replacement and revoke the old key.
- **`INVALID_API_KEY`:** check that the client uses an active key and sends it as `Authorization: Bearer ...`. Do not share the key in chat while troubleshooting.
- **`convert_sql` is missing:** verify the URL is `https://sql.wula.online/mcp`, confirm the client supports remote Streamable HTTP, then reconnect.
- **Quota error:** check the account's current limits and subscription on the SQL Migrate website. The Skill and API key do not add quota.
- **`PARSER_TIMEOUT`:** record the diagnostic ID if provided, then review whether the input is too large or complex. Do not retry automatically.
- **The MCP URL shows HTTP 405 in a browser:** the URL accepts MCP POST requests; it is not a regular web page.
