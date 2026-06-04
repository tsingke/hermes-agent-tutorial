# 科研工作流实战

## 工作流 1：文献检索与分析

```
输入： "查询Zotero里关于深度学习和生物序列比对的内容"
```

**Agent 执行过程：**

1. 通过 zotero-mcp 调用 `zotero_search_items`
2. 获取匹配文献列表
3. 调用 `zotero_get_attachment_path` 获取 PDF 路径
4. 检查文件是否存在于磁盘
5. 导出到目标目录

**实际输出示例：**

```
✅ 导出到 ~/Desktop/MSA-Papers/
├── BetaAlign — deep learning for MSA           5.1 MB
├── DeepECA — contact prediction from MSA        2.7 MB
├── AlphaSeq — Sequence Discovery with Deep RL   3.0 MB
└── Protein Residue Contact Prediction          482 KB
```

## 工作流 2：代码重构

```
输入： "让Claude Code优化我项目中的进化算法实现"
```

1. Hermes 分析项目结构（codegraph MCP）
2. 规划重构方案
3. 调用 Claude Code print 模式：
   ```
   claude -p '优化进化算法：改进选择算子' --allowedTools 'Read,Edit,Bash' --max-turns 15
   ```
4. 验证编译和测试
5. 报告修改内容

## 工作流 3：论文审稿

```
输入： "帮我审这篇论文"
```

1. 加载 `revision` 技能
2. 扫描 PaperReview 目录中的 PDF
3. 提取全文（PyMuPDF）
4. 从 6 个维度审阅：
   - 创新性
   - 方法论
   - 实验设计
   - 结果分析
   - 文献综述
   - 写作质量
5. 生成三个版本：
   - 中文详细版 (.md)
   - 英文详细版 (.md)
   - 英文提交版 (.txt)
6. 更新 Excel 追踪表

## 工作流 4：教学准备

```
输入： "帮我准备下周的深度学习课程"
```

1. 搜索最新教学资源（网络 + Zotero）
2. 创建 PPT 大纲和讲义框架
3. 生成示例代码和可视化
4. 设计课后习题
5. 导出到教学目录

## 工作流 5：MCP 服务维护

```
输入： "迁移Claude Code的MCP服务到Hermes"
```

1. 检查 Claude Code 的 ~/.claude/mcp.json
2. 为每个服务运行 `hermes mcp add`
3. 验证连接（服务必须能响应 list_tools）
4. 确认在新会话中可用
