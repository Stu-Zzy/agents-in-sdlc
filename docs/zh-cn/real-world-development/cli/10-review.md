---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和后续资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式下确定方案，在 Autopilot 模式下构建，并在 Interactive 模式下审查。
- 使用自定义说明引导智能体，随后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，评估需求、覆盖范围、技能结果和浏览器证据。
- 审查了完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 已交付的内容

本研讨会分为两个 PR 阶段，每个阶段都从已更新的 `main` 创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流**：实现筛选功能，更新说明并将其应用于功能，自定义 `quality-checks` 报告，创建 QA 配置，并添加相关测试。

从规划筛选功能到创建其 PR，你一直使用同一个对话和分支。为了简化研讨会，这些工作最终汇总到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 使用 Copilot 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 在创建 PR 前汇总这些结果、需求审查和测试覆盖情况。

新增测试应解决真实的覆盖缺口；QA 运行后无需添加测试也可能是正确结果。授权合并前，请审查代码和证据；更改之后，应重新检查受影响的验证证据。

## 最佳实践

向 Copilot 提供的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置并设置了 MCP 服务器。可以在其他对话中复用这些配置，并根据团队需求调整。说明设定规范，技能描述可重复执行的任务，自定义智能体定义专用角色，MCP 服务器连接外部工具。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择**模式和模型**。使用 **Plan** 在构建前确定方案，使用 **Interactive** 参与范围明确的更改，使用 **Autopilot** 处理边界清晰的任务。日常修改可选择速度较快的模型，复杂工作则使用能力更强的模型。

上下文和基础设施同样重要。清晰说明要构建什么、为什么构建以及如何实现，会显著影响输出。

## 继续探索

你已完成核心工作流。还可以了解一些 CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种思路。
- `/fleet`：并行协调彼此独立的子任务。
- `/worktree`：隔离处理单独的任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

熟练使用工具的最佳方式就是持续实践！将它用于生产代码、个人项目，或多年来一直想构建却未着手的小应用。与团队分享经验，也向团队成员学习。别忘了继续探索文档。

若要从终端扩展 Tailspin Toys，可继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他工作环境，可探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
