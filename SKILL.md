# long-run-harness - 长期运行 Agent 框架

## 技能介绍

让 OpenClaw 能够可靠地执行跨越多小时/多天的复杂任务，通过**初始化 Agent + 增量进度 Agent**的双层架构，解决长期运行中的上下文丢失和进度管理问题。

## 核心问题

- Agent 每次新 session 开始时没有之前工作的记忆
- 容易试图一次性完成整个任务导致上下文耗尽
- 后续 session 容易误判任务已完成
- 无法有效追踪增量进度

## 触发条件

当检测到以下情况时自动启用：
- 用户任务预估 > 3 个 tool call
- 用户明确说"长期任务"、"多步骤"、"复杂项目"
- 检测到复杂开发任务（创建应用、重构代码、多文件修改）

## 使用方法

```bash
# 手动启用
openclaw skill enable long-run-harness

# 或直接使用
/openclaw long-run-harness <任务描述>
```

## 核心组件

### 1. Initializer Agent（初始化 Agent）

在第一个 session 运行，负责：
- 创建项目基础结构
- 生成 feature-list.json（功能清单）
- 编写 init.sh（环境启动脚本）
- 创建 .progress/progress.md（进度日志）
- 初始化 git 仓库并提交

### 2. Coding Agent（增量进度 Agent）

在后续每个 session 运行，负责：
- 读取进度文件了解状态
- 运行 init.sh 验证环境
- **只实现一个功能**（防止上下文耗尽）
- 端到端测试
- 更新进度文件
- Git 提交并推送

## 文件结构

```
项目目录/
├── .long-run/
│   ├── feature-list.json    # 功能清单（JSON）
│   ├── progress.md          # 进度日志
│   └── session-log.md       # Session 详细日志
├── init.sh                  # 环境启动脚本
└── ...项目文件
```

## 开发日志

开发过程记录在：https://github.com/aaa17001/openclaw-long-run-harness

## 相关资源

- Anthropic 原文：https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Claude Code 示例：https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding
