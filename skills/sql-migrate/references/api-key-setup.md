# SQL Migrate API Key 与客户端配置操作手册

本手册说明如何创建 SQL Migrate MCP API Key、在 AI 客户端中配置、检查连接以及撤销密钥。API Key 等同于账户凭证，任何持有者都可以使用该账户的 MCP 转换额度。

## 一、创建 API Key

1. 打开 [SQL Migrate](https://sql.wula.online/) 并登录你的账户。
2. 滚动到页面下方的 **Connect an AI client（连接 AI 客户端）** 区块。
3. 在 **Key name（密钥名称）** 中填写便于辨认的设备或客户端标签，例如 `Codex-Mac`、`Claude-Code`。名称只是备注，不会改变权限或额度。
4. 点击 **Create API key（创建 API Key）**。
5. 页面会一次性显示完整密钥。立即复制并保存到 AI 客户端支持的本机安全配置中。离开页面后无法再次查看原密钥；如果没保存好，撤销该密钥并创建新的。

每把密钥使用同一账户的订阅和额度。为不同客户端分别创建密钥，方便识别来源并单独撤销。

## 二、在 AI 客户端添加 MCP 服务

在客户端的 MCP 设置中添加远程 HTTP / Streamable HTTP 服务：

- 服务名称：`sql-migrate`
- URL：`https://sql.wula.online/mcp`
- 请求头：`Authorization: Bearer <你的 API Key>`
- 预期工具：`convert_sql`

下面是通用配置形状。客户端配置格式可能不同，请按该客户端的 MCP 文档放置字段，并优先使用它提供的密钥存储或环境变量功能。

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

不要将真实密钥提交到 Git、写进此 Skill、粘贴到聊天，或放进团队共享配置。若客户端只能把密钥写入本地配置文件，请确认该文件不在项目仓库内，并限制其他用户读取；也不要将包含密钥的设置同步到公开或共享云盘。

保存设置后重启或重新连接 MCP 服务。客户端应发现 `convert_sql`，参数为 `pipeline` 和 `sql`。Skill 已安装不代表 MCP 服务已连接，也不代表密钥有效。

## 三、验证连接和执行测试

1. 先在客户端确认服务状态正常，并且工具列表中出现 `convert_sql`。初始化和工具发现本身不会执行转换。
2. 如需端到端验证，使用一条无敏感信息的合成 SQL，例如：

   ```sql
   SELECT TOP 1 id FROM dbo.users ORDER BY id;
   ```

3. 明确指定 SQL Server → PostgreSQL 后发起转换。一次成功调用会消耗一次账户转换额度。先检查当日和当月剩余额度，再进行验证；不要让客户端自动重试。
4. 预期转换结果为：

   ```sql
   SELECT id FROM dbo.users ORDER BY id LIMIT 1;
   ```

5. 检查返回的警告和额度信息。转换结果仍需在目标数据库中审查和验证。

## 四、轮换或撤销密钥

如果密钥泄露、误发到聊天或不再使用：

1. 登录 SQL Migrate，在 **Connect an AI client** 区块找到对应名称。
2. 点击该密钥旁的 **Revoke（撤销）** 并确认。撤销后，持有该密钥的客户端会立即无法继续通过它认证。
3. 若客户端仍需使用服务，在网站创建新密钥，更新该客户端的本机安全配置，然后重新连接。
4. 再次从客户端检查 `convert_sql` 是否可用。旧密钥不能恢复。

## 五、常见问题

- **看不到完整密钥：** 完整值只在创建时显示一次。创建新密钥替换，并撤销旧密钥。
- **`INVALID_API_KEY`：** 检查客户端是否使用了当前有效密钥，以及请求头是否为 `Authorization: Bearer ...`。不要把密钥发到聊天中排查。
- **找不到 `convert_sql`：** 检查 URL 是否为 `https://sql.wula.online/mcp`、客户端是否支持远程 Streamable HTTP，然后重新连接。
- **额度错误：** 到 SQL Migrate 网站查看账户额度和订阅。Skill 和 API Key 不会增加额度。
- **`PARSER_TIMEOUT`：** 记录返回的诊断编号，先检查输入是否过大或复杂；不要自动重试。
- **浏览器打开 MCP URL 显示 405：** 这是只接受 POST 的 MCP 接口，并非供浏览器直接浏览的网页。
