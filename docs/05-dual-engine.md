# 双引擎协作机制

## 概述

本教程对应的实际配置采用**双引擎架构**：

- **主引擎：** Hermes Agent + DeepSeek V4（推理规划、工具编排）
- **辅助引擎：** Claude Code + Anthropic（复杂编码、代码重构）

## 协作模式

### Print 模式（推荐）

```python
# Hermes 调用 Claude Code 执行一次性任务
terminal("cd /project && claude -p '给所有API加异常处理' "
         "--allowedTools 'Read,Edit,Bash' --max-turns 15",
         timeout=180)
```

特点：
- 一次性调用，等待完成
- 自动跳过确认对话框
- 支持结构化 JSON 输出

### 交互模式（tmux）

```python
# 启动 tmux 会话
terminal("tmux new-session -d -s claude-task -x 140 -y 40")
terminal("tmux send-keys -t claude-task 'cd /project && claude' Enter")

# 发送任务
terminal("sleep 5 && tmux send-keys -t claude-task '重构auth模块' Enter")

# 监控进度
terminal("tmux capture-pane -t claude-task -p -S -50")
```

## 工作流示例

### 算法改进工作流

```
你： "帮我改进这个优化算法"

Hermes (DeepSeek):
  1. 分析现有代码结构
  2. 规划改进方案
  3. 调用 Claude Code 执行修改
  4. 验证结果

Claude Code (Anthropic):
  1. 读取并理解代码
  2. 实施修改
  3. 运行测试
  4. 报告变更
```

### 论文写作工作流

```
你： "帮我写论文的实验部分"

Hermes:
  1. 从 Zotero 检索相关文献
  2. 分析实验结果数据
  3. 规划论文结构
  4. 起草内容
  5. Claude Code 格式化表格和图表
```

## 优势

| 方面 | 单引擎 | 双引擎 |
|------|--------|--------|
| 模型能力 | 单一模型 | DeepSeek 推理 + Claude 编码 |
| 计费 | 单一计费 | 各自计费，灵活调配 |
| 容错 | 单点故障 | 一个引擎可用时仍能工作 |
| 并行 | 顺序执行 | 可并行处理不同任务 |
