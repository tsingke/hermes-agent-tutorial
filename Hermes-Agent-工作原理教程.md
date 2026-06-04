# Hermes Agent 工作原理教程

> 面向科研工作者的技术指南
> 适用版本：Hermes Agent v0.15.x

---

## 目录

1. [Hermes Agent 是什么](#1-hermes-agent-是什么)
2. [核心架构：对话循环](#2-核心架构对话循环)
3. [工具系统：Agent 的"手"和"眼"](#3-工具系统agent-的手和眼)
4. [技能系统：可复用的过程记忆](#4-技能系统可复用的过程记忆)
5. [持久记忆：跨会话的上下文](#5-持久记忆跨会话的上下文)
6. [MCP 集成：外部能力扩展](#6-mcp-集成外部能力扩展)
7. [子代理系统：并行与委派](#7-子代理系统并行与委派)
8. [Claude Code 编排：双 Agent 协作](#8-claude-code-编排双-agent-协作)
9. [配置体系](#9-配置体系)
10. [你的专属工作流建议](#10-你的专属工作流建议)

---

## 1. Hermes Agent 是什么

Hermes Agent 是一个**开源的、提供商无关的 AI 代理框架**，由 Nous Research 开发和维护。它属于"编码代理"（Coding Agent）类别——与 Anthropic 的 Claude Code、OpenAI 的 Codex CLI 属于同一类产品。

### 与其他工具的区别

| 特性 | Hermes Agent | Claude Code | ChatGPT |
|------|:------------:|:-----------:|:-------:|
| 开源 | ✅ 完全开源 | ❌ 闭源 | ❌ 闭源 |
| 多模型 | ✅ 20+ 提供商 | ❌ 仅 Anthropic | ❌ 仅 OpenAI |
| 技能系统（过程记忆） | ✅ 原生支持 | ⚠️ 部分支持 | ❌ |
| 跨会话记忆 | ✅ | ✅（CLAUDE.md） | ✅ |
| MCP 协议 | ✅ 原生客户端 | ✅ 原生 | ⚠️ 有限 |
| 消息平台接入 | ✅ 10+ 平台 | ❌ | ❌ |
| 定时任务 | ✅ 内置 Cron | ❌ | ❌ |
| 子代理并行 | ✅ | ✅ | ❌ |

### 你的独特优势

因为你同时配置了 **Hermes Agent + DeepSeek** 和 **Claude Code + Anthropic**，形成了一个**双引擎架构**：

- **Hermes/DeepSeek**：负责推理规划、文献分析、日常任务、多工具编排
- **Claude Code/Claude**：负责复杂编码、多文件重构、大规模代码生成

两者通过终端子进程通信，互不阻塞，可以并行工作。

---

## 2. 核心架构：对话循环

我的工作核心是一个**循环**（Conversation Loop），每次你发来一条消息，我都经历以下过程：

```
用户消息 → 系统提示词构建 → LLM 调用 → 工具调用? → 是 → 执行工具 → 循环
                                                      ↓ 否
                                                  生成回复 → 呈现给用户
```

### 详细流程

```
第 1 轮：
  ┌─ 你: "帮我查 Zotero 里关于深度学习的文献"
  ├─ 我: 读取系统提示词（你的背景、可用工具、技能）
  ├─ 我: 调用 DeepSeek 推理 → 决定调用 zotero-mcp
  ├─ 我: 执行 MCP 工具 → 返回搜索结果
  └─ 我: 整理结果呈现给你

第 2 轮：
  ┌─ 你: "导出到桌面"
  ├─ 我: 调用 terminal() → cp 命令
  └─ 我: 报告结果
```

### 关键参数

- **最大轮数**（max_turns）：默认 150，防止无限循环
- **上下文压缩**（compression）：当上下文接近 token 限制时自动压缩历史
- **超时控制**：每个工具调用有独立超时，整个对话也有超时保护

### 提示词（System Prompt）的组成

每次调用 LLM 时，我看到的提示词包括：

```
┌──────────────────────────────────────────┐
│  1. 核心身份指令（你是谁、怎么做事）         │
│  2. 用户背景信息（USER.md 中的记忆）        │
│  3. 环境信息（操作系统、目录、工具状态）      │
│  4. 已加载的技能（SKILL.md）               │
│  5. 当前可用的所有工具定义（JSON Schema）    │
│  6. 对话历史                              │
│  7. 你最新的消息                           │
└──────────────────────────────────────────┘
```

---

## 3. 工具系统：Agent 的"手"和"眼"

我是纯语言模型，只能"思考"不能"行动"。工具系统让我能够与现实世界交互。

### 工具类型

| 类别 | 工具 | 作用 |
|------|------|------|
| **文件操作** | `read_file`, `write_file`, `patch`, `search_files` | 读写、编辑、搜索文件 |
| **终端** | `terminal` | 执行 Shell 命令、启动进程 |
| **代码执行** | `execute_code` | 运行 Python 脚本（可调用其他工具） |
| **浏览器** | `browser_navigate`, `browser_click`, `browser_type` | 网页自动化和测试 |
| **信息检索** | `web_search`, `session_search` | 搜索网络和过往对话 |
| **技能** | `skill_view`, `skill_manage`, `skills_list` | 管理技能库 |
| **记忆** | `memory` | 读写持久记忆 |
| **子代理** | `delegate_task` | 委派并行任务 |
| **定时任务** | `cronjob` | 管理和创建定时任务 |
| **媒体生成** | `image_generate`, `text_to_speech` | 图片和语音生成 |
| **MCP 工具** | `mcp_zotero_*`, `mcp_database_*` 等 | 外部 MCP 服务暴露的工具 |

### 工具调用流程

```
LLM 返回: tool_calls = [{name: "terminal", args: {command: "ls -la"}}]
                │
                ▼
Hermes 收到工具调用请求
                │
                ▼
安全检查（Tirith）→ 不可信? → 询问你批准
                │ 可信
                ▼
执行工具 → 返回结果（JSON 字符串）
                │
                ▼
结果追加到对话历史 → 继续循环
```

### `execute_code` vs `terminal` 的区别

| | `execute_code` | `terminal` |
|---|:---:|:---:|
| 语言 | Python | 任意 Shell 命令 |
| 可调用其他工具 | ✅ 可调用 read_file, terminal 等 | ❌ 纯 Shell |
| 适用场景 | 逻辑处理、数据过滤、条件分支 | 安装包、Git 操作、文件复制 |
| 超时 | 5 分钟 | 最长 10 分钟（前台） |

---

## 4. 技能系统：可复用的过程记忆

**技能（Skill）是 Hermes 最独特的设计之一。** 它解决了一个核心问题：AI 代理每次会话都从零开始，不会记住上次是怎么做事的。

### 技能 vs 记忆

| | 技能（Skill） | 记忆（Memory） |
|---|:---:|:---:|
| 内容 | 怎么做一件事（程序性知识） | 关于你的事实（陈述性知识） |
| 格式 | SKILL.md（YAML + Markdown） | 短文本片段 |
| 何时加载 | 任务开始时主动加载 | 每次对话自动注入 |
| 更新方式 | 主动管理（skill_manage） | 自动/手动添加 |
| 典型内容 | 审稿流程、实验步骤、代码规范 | 你的姓名、研究方向、环境路径 |

### 技能生命周期

```
创建（我自动保存经验）
  │
  ▼
使用（下次任务时我主动加载）
  │
  ▼
优化（发现缺失步骤时我自动修补）
  │
  ▼
归档（长期不用的技能被自动归档）
```

### 你已有的技能生态

通过 Claude Code 转移过来的技能（约 80+ 个），加上 Hermes 自带的技能，你已经拥有一个庞大的技能库：

```
~/.hermes/skills/
├── autonomous-ai-agents/
│   ├── hermes-agent/         ← 本教程涉及的技能
│   ├── claude-code/          ← Claude Code 编排技能
│   ├── codex/                ← OpenAI Codex 编排
│   └── opencode/             ← OpenCode 编排
├── creative/                 ← 内容创作技能
├── data-science/             ← 数据分析技能
├── devops/                   ← DevOps 技能
├── github/                   ← GitHub 工作流
├── software-development/     ← 开发技能
├── mlops/                    ← 机器学习运维
├── research/                 ← 学术研究技能
└── productivity/             ← 生产力工具
```

---

## 5. 持久记忆：跨会话的上下文

每次你和我对话，我都能看到之前保存的记忆。

### 记忆存储

```
~/.hermes/
├── memories/          ← 我的笔记（环境事实、工具技巧）
│   └── MEMORY.md
├── ...USER.md         ← 关于你的信息（偏好、背景）
└── state.db           ← 完整的会话历史（可搜索）
```

### 记忆如何影响对话

```
你: "帮我查一下Zotero"
  └─ 我阅读记忆 → 知道 Zotero 存储路径是 ~/Zotero/storage/
                  知道 zotero-mcp 已配置
                  知道你的研究方向是生物信息学
  └─ 给出更精准的搜索建议
```

### 会话搜索（session_search）

我可以搜索过去的任何对话，即使是你几天前说的内容：

```
你: "上次我们讨论的那个优化算法改进方案是什么？"
  └─ session_search("优化算法 改进 方案")
  └─ 找到相关会话 → 提取关键结论
```

---

## 6. MCP 集成：外部能力扩展

MCP（Model Context Protocol）是一种标准协议，让 AI 代理可以连接外部服务。你已经在 Claude Code 里配置了 MCP 服务，我们也把它迁移到了 Hermes。

### 你的 MCP 服务

```
hermes mcp list

  Name               Tools    来源
  ────────────────   ──────   ──────────────
  codegraph          7 个     Claude Code 共享
  database-server    10 个    Claude Code 共享
  playwright         23 个    Claude Code 共享
  desktop-commander  26 个    Claude Code 共享
  zotero-mcp         55 个    Claude Code 共享
```

### MCP 工作原理

```
Hermes Agent 启动时
       │
       ▼
读取 config.yaml 中的 mcp_servers 配置
       │
       ▼
为每个服务器启动子进程（stdio 模式）
       │
       ▼
调用 list_tools() 发现工具列表
       │
       ▼
注册为 mcp_{server}_{tool} 格式
       │
       ▼
在对话中作为原生工具可用
```

MCP 服务是**共享的**——同一个服务进程可以同时被 Hermes 和 Claude Code 使用，不需要重复安装。

---

## 7. 子代理系统：并行与委派

对于复杂任务，我可以创建子代理（Subagent）并行工作。

### 委派模式

```
你: "帮我同时做三件事：
     1. 搜索文献
     2. 写代码
     3. 整理笔记"
        │
        ▼
delegate_task(tasks=[
  {goal: "搜索XX文献", toolsets: ["web"]},
  {goal: "写YY代码", toolsets: ["terminal", "file"]},
  {goal: "整理ZZ笔记", toolsets: ["file"]}
])
        │
        ▼
┌────────┐ ┌────────┐ ┌────────┐
│子代理 A  │ │子代理 B  │ │子代理 C  │  ← 并行执行
│搜文献    │ │写代码    │ │整理笔记  │
└────┬───┘ └────┬───┘ └────┬───┘
     │          │          │
     ▼          ▼          ▼
  返回各自的结果 → 我汇总呈现给你
```

### 何时使用子代理

| 场景 | 说明 |
|------|------|
| 并行独立任务 | 同时搜索、写代码、读文件 |
| 上下文隔离 | 避免大量中间结果撑爆你的对话上下文 |
| 长时间任务 | 后台运行，你继续和我聊天 |

### 限制

- 最多 **3 个并行子代理**
- 子代理**不能嵌套**创建子代理
- 子代理**不能**问用户问题

---

## 8. Claude Code 编排：双 Agent 协作

这是你的独特优势——Hermes + Claude Code 双引擎。

### 工作模式

```
你: "帮我重构这个优化算法的代码"
       │
       ▼
Hermes/DeepSeek（我）       Claude Code（它）
  ┌──────────────┐         ┌──────────────┐
  │ 分析任务需求    │         │ 执行具体编码    │
  │ 规划执行步骤    │  ──→   │ 读写文件       │
  │ 理解项目结构    │  调用    │ 运行测试       │
  │ 验证结果       │         │ Git 操作       │
  └──────────────┘         └──────────────┘
```

### 调用示例

```
你: "让 Claude Code 帮我优化这个模块"
我内部执行:
  terminal("cd /project && claude -p '优化src/algorithm.py...' 
            --allowedTools 'Read,Edit,Bash' --max-turns 15",
           timeout=180)
```

### Print 模式 vs 交互模式

| | Print 模式 (`-p`) | 交互模式（tmux） |
|---|:---:|:---:|
| 启动 | 即时 | 需 tmux 准备 |
| 交互 | 一次性 | 多轮对话 |
| 权限 | 跳过确认 | 需要处理确认对话框 |
| 适合 | 明确的一次性任务 | 需要迭代的复杂工作 |
| 监控 | 等待完成 | 可随时查看进度 |

---

## 9. 配置体系

### 主要配置文件

```
~/.hermes/
├── config.yaml     ← 主配置（模型、工具、安全、显示等）
├── .env            ← API Key 和密钥（不出现在对话中）
├── auth.json       ← OAuth 令牌
├── skills/         ← 技能存储
├── memories/       ← 记忆存储
│   ├── USER.md     ← 关于你的信息
│   └── MEMORY.md   ← 我的笔记
├── sessions/       ← 会话记录
├── logs/           ← 运行日志
└── state.db        ← 会话数据库
```

### 常用配置命令

```bash
hermes config show              # 查看当前配置
hermes config edit              # 编辑配置
hermes model                    # 切换模型/提供商
hermes doctor                   # 健康检查
hermes tools list               # 查看可用工具
hermes skills list              # 查看已安装技能
hermes mcp list                 # 查看 MCP 服务
hermes status                   # 查看组件状态
```

---

## 10. 你的专属工作流建议

结合你的研究方向和工作场景，以下是我推荐的高效工作流：

### 科研论文

```
你: "帮我写一篇关于 [优化算法改进] 的论文"

1. 我分析你的 Zotero 文献库 → 找到相关文献
2. 我搜索最新论文 → 补充文献综述
3. 我规划论文结构 → 创建大纲
4. 我让 Claude Code 写实验代码
5. 我起草各章节内容
6. 你审阅修改
```

### 代码开发

```
你: "实现一个新的进化算法变体"

1. 我分析你的算法库结构
2. 我规划算法设计（基于 skill: algoptim）
3. 我让 Claude Code 实现核心代码
4. 我运行测试验证
5. 我生成文档和实验结果
```

### 教学辅助

```
你: "帮我准备下周的深度学习课程"

1. 我搜索最新的教学资源
2. 我创建 PPT 大纲
3. 我编写示例代码
4. 我设计课后习题
```

### 团队协作

```
你: "帮我检查研究生的实验代码"

1. 我让 Claude Code review 代码
2. 我分析实验结果
3. 我生成修改建议
4. 我整理反馈报告
```

### 日常信息处理

```
你: "整理这周读的论文笔记"

1. 我读你的 Obsidian 笔记
2. 我提取关键信息
3. 我按主题分类整理
4. 我生成周报
```

---

## 附录 A：技术栈总结

```
┌─────────────────────────────────────────────────────┐
│                  你的 AI 工具栈                       │
├───────────────────────────┬─────────────────────────┤
│   Hermes Agent (DeepSeek)  │   Claude Code (Claude)  │
│                           │                         │
│   • 推理规划               │   • 复杂编码             │
│   • 文献分析               │   • 多文件重构           │
│   • 工具编排               │   • 大规模代码生成       │
│   • 多任务并行             │   • PR Review           │
│   • 定时任务               │                         │
│   • 消息平台               │                         │
├───────────────────────────┴─────────────────────────┤
│                   共享基础设施                        │
│                                                     │
│   Zotero (文献) │ Obsidian (笔记) │ Git (代码)       │
│   MCP 服务 (zotero/database/playwright/codegraph)   │
│   macOS (Apple Silicon) + 终端                       │
└─────────────────────────────────────────────────────┘
```

## 附录 B：常用命令速查

```bash
# 会话管理
hermes                         # 启动新对话
hermes -r <session_id>         # 恢复指定会话
hermes --continue              # 恢复最近会话
hermes chat -q "查询"          # 单次查询（非交互）

# 技能管理
hermes skills list             # 查看已安装技能
hermes skills search "关键词"   # 搜索技能中心
hermes skills install <id>     # 安装技能

# MCP 服务
hermes mcp list                # 查看 MCP 服务
hermes mcp add <name> --command <cmd> --args ...  # 添加服务
hermes mcp test <name>         # 测试服务连接

# 配置与诊断
hermes doctor                  # 健康检查
hermes config show             # 查看配置
hermes model                   # 切换模型
```

---

> 最后更新：2026 年 6 月
> 
> 本文档由 Hermes Agent 根据实际运行机制自动生成，旨在帮助你（教授/导师）和你的学生团队快速理解和使用这个 AI 代理系统。
