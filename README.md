# long-run-harness

OpenClaw 长期运行 Agent 框架

## 📖 背景

基于 Anthropic 研究：[Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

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
cd ~/.openclaw/skills
git clone https://github.com/aaa17001/openclaw-long-run-harness.git
openclaw skill enable long-run-harness
```

## 📝 开发日志

| Session | 日期 | 完成内容 | 状态 |
|---------|------|----------|------|
| 1 | 2026-03-18 11:40 | 技能框架创建 | ✅ |
| 2 | 2026-03-18 11:50 | GitHub 推送 | ✅ |
| 3 | 2026-03-18 12:37 | 技能测试 | ✅ |

### Session 3 测试结果

**测试场景**: 创建待办事项应用

**测试结果**: ✅ 成功

**完成内容**:
- ✅ 创建项目结构 (.long-run/, src/, tests/)
- ✅ 生成 feature-list.json (3 个功能点)
- ✅ 编写 init.sh 启动脚本
- ✅ 创建 progress.md 进度日志
- ✅ Git 初始化并提交

**输出验证**:
```
✅ 初始化完成！
项目结构已创建
功能清单：3 个功能点
下一步：实现 feat-001
```

**下一步**:
- 实现 Coding Agent 流程
- 添加端到端测试
- 优化提示词

## 🔗 相关资源

- [Anthropic 研究原文](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [OpenClaw 文档](https://docs.openclaw.ai)
