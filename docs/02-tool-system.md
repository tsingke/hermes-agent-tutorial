# 工具系统详解

## 概述

工具（Tools）是 Agent 与外部世界交互的桥梁。每个工具都是一个带 JSON Schema 的函数，LLM 根据任务需要选择调用。

## 工具注册机制

每个工具遵循相同的注册模式：

```python
# tools/example_tool.py
from tools.registry import registry

def example_handler(param: str, task_id: str = None) -> str:
    # 实现逻辑
    return json.dumps({"success": True, "data": "..."})

registry.register(
    name="example_tool",
    toolset="core",
    schema={
        "name": "example_tool",
        "description": "工具描述",
        "parameters": {
            "type": "object",
            "properties": {
                "param": {"type": "string"}
            },
            "required": ["param"]
        }
    },
    handler=example_handler,
    check_fn=lambda: True,  # 检查前置条件
)
```

## 工具分类详表

### 文件操作类

| 工具 | 功能 | 替代命令 |
|------|------|---------|
| `read_file` | 带行号的文件阅读 | 替代 cat/head |
| `write_file` | 写入/覆盖文件 | 替代 echo > |
| `patch` | 精确查找替换 | 替代 sed |
| `search_files` | 正则搜索内容/文件名 | 替代 grep/find |

### 执行类

| 工具 | 功能 | 超时 |
|------|------|------|
| `terminal` | Shell 命令执行 | 默认 3min，最大 10min |
| `execute_code` | Python 沙箱执行 | 5min，可调用其他工具 |
| `process` | 后台进程管理 | — |

### 推理类

| 工具 | 功能 | 触发条件 |
|------|------|---------|
| `delegate_task` | 子代理委派 | 复杂任务可并行时 |
| `cronjob` | 定时任务 | 需要周期性执行时 |

### 信息检索类

| 工具 | 功能 |
|------|------|
| `web_search` | 互联网搜索 |
| `session_search` | 过往会话全文检索 |
| `skill_view` | 加载技能文件 |

## MCP 工具

MCP 工具在 Agent 启动时从配置文件自动发现并注册，命名格式为 `mcp_{server}_{tool}`。

## execute_code 使用场景

`execute_code` 特别适合需要**条件分支**和**循环处理**的场景：

```python
from hermes_tools import terminal

# 批量处理文件
for f in files:
    r = terminal(f"wc -l {f}")
    if int(r['output'].split()[0]) > 100:
        print(f"{f}: 大文件 ({r['output']})")
```
