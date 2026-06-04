# Hermes Agent 工作原理教程

> **双引擎 AI 代理架构 — Hermes Agent (DeepSeek) + Claude Code (Anthropic)**
>
> 面向科研工作者的系统性技术指南

<p align="center">
  <img src="https://raw.githubusercontent.com/tsingke/hermes-agent-tutorial/main/assets/architecture-overview.svg?v=2" alt="架构总览" width="85%">
</p>

<p align="center">
  <a href="#">
    <img src="https://img.shields.io/badge/版本-v0.15-22d3ee" alt="版本">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/平台-macOS | Linux | Windows-34d399" alt="平台">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/模型-DeepSeek | Claude | 20+-a78bfa" alt="模型">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/许可证-MIT-fbbf24" alt="许可证">
  </a>
  <a href="README.en.md">
    <img src="https://img.shields.io/badge/English-Readme-64748b" alt="English">
  </a>
</p>

---

## 📖 概述

本教程系统性地介绍了 **Hermes Agent** 的工作原理及其在科研场景中的应用。内容涵盖核心架构、工具系统、技能与记忆机制、MCP 集成、双引擎协作等关键主题。

**目标读者：** 高校科研人员（教授、研究生），技术背景，希望用 AI Agent 提升科研效率。

### 双引擎架构

<p align="center">
  <img src="https://raw.githubusercontent.com/tsingke/hermes-agent-tutorial/main/assets/dual-engine.svg?v=2" alt="双引擎架构" width="80%">
</p>

本教程对应的实际配置使用 **Hermes Agent + DeepSeek V4** 作为核心引擎，**Claude Code + Anthropic** 作为辅助编码引擎。两者通过共享文件系统和 MCP 服务协同工作，互不阻塞，可并行调度。

---

## 📚 内容结构

```
📁 hermes-agent-tutorial/
├── 📄 README.md              ← 中文首页（默认）
├── 📄 README.en.md           ← English Version
├── 📁 assets/
│   ├── architecture-overview.svg   ← 架构总览图
│   ├── dual-engine.svg            ← 双引擎协作图
│   └── conversation-loop.svg      ← 对话循环图
├── 📁 docs/
│   ├── 01-core-loop.md            ← 核心对话循环
│   ├── 02-tool-system.md          ← 工具系统详解
│   ├── 03-skills-and-memory.md    ← 技能与记忆系统
│   ├── 04-mcp-integration.md      ← MCP 外部服务集成
│   ├── 05-dual-engine.md          ← 双引擎协作机制
│   └── 06-workflows.md            ← 科研工作流实战
├── 📁 examples/
│   ├── zotero-literature-search.md     ← 示例：Zotero 文献检索
│   ├── code-refactoring.md             ← 示例：代码重构
│   └── paper-writing-workflow.md       ← 示例：论文写作工作流
└── 📄 CHANGELOG.md
```

---

## 🚀 核心特性

### 1. 对话循环

<p align="center">
  <img src="https://raw.githubusercontent.com/tsingke/hermes-agent-tutorial/main/assets/conversation-loop.svg?v=2" alt="对话循环" width="75%">
</p>

核心技术机制：

- **迭代式推理：** 每次用户消息触发 LLM 推理 → 工具调用 → 结果返回 → 再推理的循环
- **最大 150 轮：** 防止无限循环，安全兜底
- **上下文压缩：** 接近 token 限制时自动压缩历史对话
- **安全审查：** 所有工具调用经过 Tirith 安全引擎审查

### 2. 工具系统（25+ 原生工具）

| 类别 | 工具 | 用途 |
|------|------|------|
| 文件操作 | `read_file`, `write_file`, `patch`, `search_files` | 文件的读写编辑搜索 |
| 终端 | `terminal` | Shell 命令执行、进程管理 |
| 代码执行 | `execute_code` | 带工具调用的 Python 沙箱 |
| 网页 | `browser_navigate`, `browser_click` 等 | 浏览器自动化 |
| 搜索 | `web_search`, `session_search` | 网络和会话历史搜索 |
| 子代理 | `delegate_task` | 并行委派子任务 |
| 定时 | `cronjob` | 定时任务调度 |
| 技能 | `skill_view`, `skill_manage` | 技能系统管理 |
| 记忆 | `memory` | 跨会话持久记忆 |
| 创作 | `image_generate`, `text_to_speech` | 媒体生成 |

### 3. 技能系统（80+ 可复用知识）

技能是 Hermes Agent 的核心创新——它让 AI 能够从经验中学习：

```
用户: "帮我审稿"
  → 我自动加载 "revision" 技能
  → 按照技能定义的审稿流程（6 维度分析）
  → 生成中英文审稿报告
  → 更新 Excel 追踪表
```

**你已有技能涵盖：** 学术审稿、优化算法分析、论文写作、文献管理、PPT 生成、字幕转换等 80+ 个领域。

### 4. MCP 外部服务

通过 [Model Context Protocol](https://modelcontextprotocol.io) 集成外部能力：

| 服务 | 工具数 | 功能 |
|------|--------|------|
| Zotero MCP | 55 个 | 文献检索、注释管理、标签搜索 |
| Database Server | 10 个 | SQL 查询、表管理 |
| Playwright | 23 个 | 浏览器自动化测试 |
| Desktop Commander | 26 个 | 桌面文件与进程管理 |
| Codegraph | 7 个 | 代码图谱分析 |

### 5. 双引擎协作

> **Hermes (DeepSeek)** = 大脑（规划、分析、编排）
> **Claude Code (Claude)** = 双手（编码、重构、实现）

当任务需要复杂代码修改时，Hermes 通过终端子进程调用 Claude Code，实现：

- **计费分离：** DeepSeek 和 Anthropic 各自计费
- **并行工作：** 一个引擎分析文献，另一个同时重构代码
- **共享上下文：** 同一文件系统，无缝衔接

---

## 🎯 科研场景实战

### 📝 论文写作与发表

```
你请求 → 我分析 Zotero 文献 → 规划文章结构
       → Claude Code 写实验代码
       → 我起草各章节 → 导出到工作目录
```

### 🔬 文献管理与分析

```
你请求 → 我检索 Zotero（55+ 工具）
       → 提取关键信息
       → 按主题分类总结
       → 导出到指定目录
```

### 💻 算法研究与实现

```
你请求 → 我加载 algoptim 技能
       → 分析算法论文/代码
       → 规划改进方案
       → Claude Code 实现 → 测试验证
```

### 👨‍🏫 教学辅助

```
你请求 → 我搜索最新资源
       → 创建 PPT 大纲
       → 生成示例代码
       → 设计习题
```

---

## ⚙ 快速开始

```bash
# 安装 Hermes Agent
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

# 启动交互式对话
hermes

# 健康检查
hermes doctor

# 切换模型
hermes model

# 查看技能
hermes skills list

# 查看 MCP 服务
hermes mcp list
```

---

## 📊 配置环境

| 工具 | 版本 | 用途 |
|------|------|------|
| Hermes Agent | v0.15.1 | 核心 AI 代理框架 |
| DeepSeek V4 Flash | — | 主要推理引擎 |
| Claude Code | v2.1.156 | 辅助编码引擎 |
| Zotero | — | 文献管理，55 个 MCP 工具 |
| macOS | Sonoma | 操作系统（Apple Silicon） |

详细配置见 `~/.hermes/config.yaml` 和 `~/.hermes/.env`。

---

## 📖 延伸阅读

- [Hermes Agent 官方文档](https://hermes-agent.nousresearch.com/docs/)
- [Model Context Protocol 规范](https://modelcontextprotocol.io)
- [Claude Code CLI 参考](https://code.claude.com/docs/en/cli-reference)
- [Zotero MCP 服务](https://github.com/chenglou/zotero-mcp-server)

---

## 📄 许可

本项目采用 MIT 许可证。Hermes Agent 核心框架由 [Nous Research](https://nousresearch.com) 开发和维护。

<p align="center">
  <sub>最后更新：2026 年 6 月 · 由 Hermes Agent 自动生成</sub>
</p>
