---
tags:
  - 生态系统
  - 测试
  - QA Agent
  - MCP
aliases:
  - Agent QA
  - 自改进 QA Agent
  - 软件测试代理
---

# Agent QA 自改进测试代理

## 一句话理解

Agent QA 是面向软件团队的源码可用自改进 QA Agent：测试者用自然语言描述 Web 或移动端用户流程，代理执行检查、保留证据，并通过持久化测试记忆复用已验证的路径与故障经验。

## 核心能力

| 能力 | 说明 |
|------|------|
| 自然语言测试 | 将用户流程与断言写成自然语言，而非绑定具体选择器 |
| 持久化测试记忆 | 跨运行保存已验证的界面路径、失败分类与修正经验 |
| 证据留存 | 为测试结果保留截图、日志等可追溯证据 |
| 多种入口 | 提供 Dashboard、CLI、MCP 服务与 3 个代理 Skills |
| 模型接入 | 支持 OpenAI、Anthropic 兼容端点，以及 Gemini 与本地模型 |

## 与 OpenClaw 生态的关系

Agent QA 可作为 [[OpenClaw 社区工具|社区工具]]视角下的外部软件测试能力。项目提供 `agent-qa mcp` 接口，可供支持 [[MCP 协议|MCP]] 的代理宿主调用；同时附带测试编写、结果分诊和调试修复 3 个 Skills。

它不是 OpenClaw 官方插件，也不是 [[ClawHub 官方技能注册表|ClawHub]] 原生 Skill。是否接入某个 OpenClaw 部署，仍需根据该部署的适配器、权限与运行环境单独配置和验证。

## 使用边界

- 适合重复执行 Web、移动端用户旅程和 UI/集成回归测试。
- 不能替代单元测试、负载测试或专门的 API 契约测试。
- 持久化记忆前应隔离租户与环境，并清理凭据、个人数据和短期会话值。
- 涉及生产写入、购买、删除等高影响动作时，仍应保留人工审批。

## 相关笔记

- [[OpenClaw 社区工具]]
- [[MCP 协议]]
- [[Skills 市场]]
- [[记忆系统]]
- [[Tool Use 机制]]

## 外部链接

- [Agent QA GitHub](https://github.com/vostride/agent-qa)
- [Agent QA 文档](https://vostride.com/docs/agent-qa)
- [FSL-1.1-ALv2 许可证](https://github.com/vostride/agent-qa/blob/main/LICENSE)
