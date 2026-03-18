# long-run-harness

OpenClaw 长期运行 Agent 框架 - 让 AI 能够可靠地执行跨越多小时/多天的复杂任务

## 📖 背景

基于 Anthropic 的研究：[Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

核心洞察：通过**初始化 Agent + 增量进度 Agent**的双层架构，解决长期运行中的上下文丢失问题。

## 🎯 解决的问题

- ❌ Agent 每次新 session 开始时没有之前工作的记忆
- ❌ 容易试图一次性完成整个任务导致上下文耗尽
- ❌ 后续 session 容易误判任务已完成
- ❌ 无法有效追踪增量进度

## ✅ 解决方案

| 问题 | 解决方案 |
|------|----------|
| 上下文丢失 | `.long-run/progress.md` 进度日志 |
| 一次做太多 | 每 session 只做一个功能 |
| 过早宣布完成 | JSON 功能清单 + 强制测试 |
| 环境损坏 | `init.sh` + 基础验证测试 |

## 📦 安装

```bash
# 克隆技能
cd ~/.openclaw/skills
git clone https://github.com/aaa17001/openclaw-long-run-harness.git

# 启用技能
openclaw skill enable long-run-harness
```

## 🚀 使用

### 自动触发

当检测到复杂任务时自动启用：
- 任务预估 > 3 个 tool call
- 用户说"长期任务"、"多步骤"
- 复杂开发任务

### 手动触发

```bash
/openclaw long-run-harness <任务描述>
```

## 📁 项目结构

```
.long-run/
├── feature-list.json    # 功能清单（JSON）
├── progress.md          # 进度日志
└── session-log.md       # Session 详细日志

init.sh                  # 环境启动脚本
```

## 📝 开发日志

| Session | 日期 | 完成内容 | 状态 |
|---------|------|----------|------|
| 1 | 2026-03-18 11:40 | 技能框架创建 | ✅ |
| 2 | 2026-03-18 11:50 | GitHub 仓库创建并推送 | ✅ |
| 3 | - | 功能测试和优化 | ⏳ |

## 🔗 相关资源

- [Anthropic 研究原文](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Code 示例](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding)
- [OpenClaw 文档](https://docs.openclaw.ai)

## 📄 License

MIT
