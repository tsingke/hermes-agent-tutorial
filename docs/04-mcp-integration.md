# MCP 外部服务集成

## 概述

MCP（Model Context Protocol）是一种标准化的服务集成协议，让 AI Agent 能够连接外部工具和服务。

## 配置方式

在 `~/.hermes/config.yaml` 中配置：

```yaml
mcp_servers:
  server_name:
    command: "npx"              # 启动命令
    args: ["-y", "package"]     # 命令参数
    env:                        # 环境变量（可选）
      API_KEY: "value"
    timeout: 120                # 超时（秒）
```

## 当前已配置服务

| 服务 | 工具数 | 用途 |
|------|--------|------|
| Zotero MCP | 55 | 文献检索、注释管理、标签搜索、PDF 操作 |
| Database Server | 10 | SQL 查询、表管理、数据导出 |
| Playwright | 23 | 浏览器自动化、截图、表单填写 |
| Desktop Commander | 26 | 文件管理、进程控制、桌面操作 |
| Codegraph | 7 | 代码结构分析、依赖图 |

### Zotero MCP 详解

最常用的服务，55 个工具涵盖：

- **检索类：** `zotero_search_items`, `zotero_search_by_tag`, `zotero_semantic_search`
- **元数据：** `zotero_get_item_metadata`, `zotero_get_item_fulltext`
- **文件：** `zotero_get_attachment_path`, `zotero_read_pdf_pages`
- **管理：** `zotero_create_note`, `zotero_create_annotation`
- **批注：** `zotero_get_annotations`, `zotero_update_annotation`
- **引用：** `zotero_add_by_doi`, `zotero_add_by_url`

## 服务发现流程

```
Agent 启动
  → 读取 mcp_servers 配置
  → 为每个服务启动子进程（stdio 模式）
  → 调用 list_tools() 发现工具
  → 注册为 mcp_{server}_{tool}
  → 在对话中作为原生工具可用
```

## 共享机制

MCP 服务可以同时被多个 Agent 共享。本配置中，Zotero MCP 等服务同时被 Hermes Agent 和 Claude Code 使用，无需重复安装。
