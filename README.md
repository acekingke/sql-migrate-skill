# SQL Migrate Skill

一个通过 SQL Migrate MCP 服务转换 SQL 方言的 Agent Skill。Skill 负责识别转换方向、准备请求并解释结果；转换由 SQL Migrate 服务完成。

## 支持范围

| 源数据库 | 目标数据库 | MCP pipeline |
| --- | --- | --- |
| SQL Server T-SQL | PostgreSQL | `tsql2postgres` |
| SQL Server T-SQL | MySQL 8.x | `tsql2mysql` |
| Oracle PL/SQL | PostgreSQL | `oracle2postgres` |

服务地址：<https://sql.wula.online/mcp>。每次转换使用登录账户的订阅和额度。Skill 不包含转换引擎，不创建 API Key，也不提供额外额度。

## 安装和连接

安装 `skills/sql-migrate/` 下的 Skill 文件，并在兼容 MCP 的 AI 客户端中单独添加远程服务。API Key 的创建、配置、验证和撤销步骤见[中文操作手册](skills/sql-migrate/references/api-key-setup.md)或[English setup guide](skills/sql-migrate/references/api-key-and-client-setup.md)。

请勿把 API Key 写入本仓库、Skill 文件、共享设置、截图或聊天。发布仓库中只使用占位符。

## 使用

在客户端中调用 `$sql-migrate`，明确转换方向并提供 SQL，例如：

> 使用 $sql-migrate 将这段 SQL Server 查询转换为 PostgreSQL，并单独列出警告。

用户未授权远程发送时，Skill 会先说明 SQL 将发送到 SQL Migrate 且会消耗账户额度，再请求确认。请在目标数据库中检查转换结果、警告、数据类型和业务语义。

## 项目结构

- `skills/sql-migrate/SKILL.md`：Skill 行为说明
- `skills/sql-migrate/agents/openai.yaml`：Codex UI 元数据与 MCP 服务依赖
- `skills/sql-migrate/references/setup.md`：Skill 调用与 MCP 接入概要
- `skills/sql-migrate/references/api-key-setup.md`：中文 API Key 操作手册
- `skills/sql-migrate/references/api-key-and-client-setup.md`：English API key and client setup guide
- `tests/cases.md`：手工行为检查清单
- `tests/fixtures/`：合成 JSON-RPC 成功、警告和错误响应

## 开发校验

```bash
python /path/to/skill-creator/scripts/quick_validate.py skills/sql-migrate
```

本地测试清单见 [`tests/cases.md`](tests/cases.md)。发布前确认包内没有真实 API Key、真实用户 SQL、服务日志或项目私有源码。
