# 技能与记忆系统

## 概述

Hermes Agent 拥有两套持久化机制：

- **技能（Skills）：** 程序性知识——怎么做一件事
- **记忆（Memory）：** 陈述性知识——关于用户和环境的事实

## 技能系统

### 技能文件格式

每个技能是一个 SKILL.md 文件，位于 `~/.hermes/skills/`：

```markdown
---
name: revision
description: 学术论文自动审稿系统
version: 1.0.0
author: Agent
---

# revision 技能

## 触发条件
当用户提及"审稿"、"论文评审"、"review papers" 时

## 工作流程
1. 扫描审稿目录中的未审 PDF
2. 提取全文文本
3. 从 6 个维度全面审阅
4. 生成中英文审稿报告
5. 更新追踪表
```

### 技能生命周期

```
创建（Agent 自动保存经验）
  → 使用（下次任务主动加载）
  → 优化（发现缺失自动修补）
  → 归档（长期不用自动归档）
```

### 技能管理命令

```bash
hermes skills list              # 列出已安装技能
hermes skills search "审稿"      # 搜索技能中心
hermes skills install <id>      # 安装新技能
hermes skills uninstall <name>  # 卸载技能
hermes skills config            # 按平台启用/禁用
```

### 已有技能覆盖领域

| 类别 | 技能示例 | 数量 |
|------|---------|------|
| 学术审稿 | revision | 1 |
| 算法分析 | algoptim | 1 |
| 论文写作 | paper-write-sci, nsfc-* | 10+ |
| 文献管理 | systematic-literature-review | 1 |
| 前端设计 | huashu-design, hyperframes | 10+ |
| 内容创作 | brandkit, ascii-art | 5+ |
| 工具 | smart-search, obsidian-* | 5+ |

## 记忆系统

### 存储位置

```
~/.hermes/memories/USER.md   ← 关于你的信息
~/.hermes/memories/MEMORY.md ← Agent 的工作笔记
```

### 记忆内容示例

```
研究方向：智能优化算法、深度学习、生物信息学
偏好：简洁直接的沟通风格
工具链：Hermes + DeepSeek + Claude Code + Zotero + Obsidian
```

### 记忆与技能的区别

| 维度 | 技能 Skills | 记忆 Memory |
|------|-------------|-------------|
| 内容 | 怎么做一件事 | 关于你的事实 |
| 格式 | SKILL.md (YAML+Markdown) | 短文本片段 |
| 更新 | 主动管理 | 自动/手动 |
| 跨会话 | ✅ | ✅ |
| 典型 | 审稿流程、实验步骤 | 研究方向、偏好 |
