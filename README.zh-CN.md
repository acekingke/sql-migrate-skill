# SQL Migrate Skill

[English](README.md) | [简体中文](README.zh-CN.md)

这是一个通过 SQL Migrate MCP 服务转换 SQL 方言的 Agent Skill。Skill 负责识别转换方向、准备请求并解释结果，SQL 转换由 SQL Migrate 服务完成。

## 支持的转换方向

| 源数据库 | 目标数据库 | MCP pipeline |
| --- | --- | --- |
| SQL Server T-SQL | PostgreSQL | `tsql2postgres` |
| SQL Server T-SQL | MySQL 8.x | `tsql2mysql` |
| Oracle PL/SQL | PostgreSQL | `oracle2postgres` |

MCP 服务地址：<https://sql.wula.online/mcp>。每次转换使用已登录账户的订阅和额度。Skill 不包含转换引擎，不创建 API Key，也不提供额外额度。

## 安装和连接

安装 `skills/sql-migrate/` 下的 Skill 文件，并在兼容 MCP 的 AI 客户端中单独配置远程 MCP 服务。创建、配置、验证和撤销 API Key 的说明请参阅[中文操作手册](skills/sql-migrate/references/api-key-setup.md)或[英文操作手册](skills/sql-migrate/references/api-key-and-client-setup.md)。

不要将真实 API Key 加入本仓库、Skill 文件、共享设置、截图或聊天。公开的配置示例只使用占位符。

## Claude Code

仓库包含 Claude Code 插件，可一次安装 Skill 并连接 SQL Migrate MCP。先添加本仓库的 marketplace，再安装插件：

```text
/plugin marketplace add acekingke/sql-migrate-skill
/plugin install sql-migrate@sql-migrate
```

按提示输入 SQL Migrate API Key。插件将密钥标记为敏感信息，Claude Code 会遮蔽输入并保存到凭据存储中。如果安装时没有出现配置提示，可在 `/plugin` 的 **Installed → SQL Migrate → Configure options** 中设置。详细步骤见 [Claude Code 配置说明](skills/sql-migrate/references/setup.md#claude-code)。

Claude Code 也支持直接安装 `skills/sql-migrate/` 中的独立 `SKILL.md`。将其复制到 `~/.claude/skills/sql-migrate/`（所有项目可用）或某个项目中的 `.claude/skills/sql-migrate/`，再单独配置 MCP 服务即可。

## 使用

在客户端中调用 `$sql-migrate`，并明确转换方向，例如：

> 使用 $sql-migrate 将这段 SQL Server 查询转换为 PostgreSQL，并单独列出警告。

首次远程转换前，Skill 会说明所选 SQL 将发送到 SQL Migrate 并消耗账户额度。如果用户尚未授权远程发送，Skill 会先请求确认。请结合目标数据库检查转换结果、警告、数据类型和业务语义。

## 仓库结构

- `skills/sql-migrate/SKILL.md` — Skill 行为和转换流程
- `skills/sql-migrate/agents/openai.yaml` — Codex 界面元数据及 MCP 服务依赖
- `skills/sql-migrate/references/setup.md` — MCP 连接概述和故障排查
- `skills/sql-migrate/references/api-key-setup.md` — 中文 API Key 操作手册
- `skills/sql-migrate/references/api-key-and-client-setup.md` — 英文 API Key 操作手册
- `tests/cases.md` — 手工行为检查清单
- `tests/fixtures/` — 合成 JSON-RPC 成功、警告和错误响应

## 校验

```bash
python /path/to/skill-creator/scripts/quick_validate.py skills/sql-migrate
```

手工测试清单见 [`tests/cases.md`](tests/cases.md)。发布前请确认包内没有真实 API Key、用户 SQL、服务日志或项目私有源码。
