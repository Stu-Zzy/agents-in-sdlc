---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几个练习中，你让 Copilot 云智能体处理了三项任务，以改善用户体验并添加新功能。云智能体会异步自主工作，但监控任务进度依然十分重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个中央管理面板中，可以查看所有创建了未关闭拉取请求（PR）的智能体任务，了解它执行的操作，甚至引导正在进行的会话。

本课将：

- 查看智能体页面，监控云智能体任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队发现同时添加浅色模式也很合适。既然正在更新网站样式并添加模式切换功能，将浅色模式一并加入也很合理。现在引导智能体，要求它同时添加浅色和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。这里应包含已分配给 Copilot 的任务，例如：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的其他步骤。

> [!NOTE]
> 列出的步骤取决于 Copilot 当前的工作状态和执行方式，因此可能各不相同。

4. 另请查看右侧显示的拉取请求面板，以便查看 PR 和更改的文件。

## 引导云智能体

现在已经了解当前任务，接下来要求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择有关添加高对比度模式的会话。会话标题会因 Copilot 采用的名称和当前工作状态而异。

    ![智能体中央管理面板中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始执行任务。看到类似的消息时，就表示已进入这一阶段。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

    ```plaintext
    我们正在实现高对比度模式，也请添加浅色模式。此模式也应提供一个开关，让用户选择自己偏好的显示模式。
    ```

    ![智能体页面中突出显示“Steer active session while Copilot is working”对话框的任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 注意 Copilot 会确认收到提示词，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。完成发送提示词时正在进行的步骤后，它会把新要求纳入后续工作流程。

这可能还需要几分钟，正好可以暂停一下，回顾至今学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中央工作区。通过该面板，你可以跟踪所有正在进行和已完成的任务、审查当前工作，甚至重定向正在运行的任务以调整范围或提供更多指导。

本课中，你：

- 使用智能体页面监控了云智能体任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，接下来可以[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
