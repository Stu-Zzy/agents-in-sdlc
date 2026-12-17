---
title: "第 12 课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流、审查拉取请求，并确认 Space Quiz 已上线。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

为 Space Quiz 部署一个公开网站，使用 GitHub Pages 让更多人访问。Copilot 可以准备工作流并引导部署，但仍需审查更改并确认网站已上线。

本课将：

- 让 Copilot 配置 GitHub Pages 部署。
- 在合并前审查工作流和拉取请求。
- 跟进部署，并验证发布的网站。

## 场景

Space Quiz 已在 GitHub 存储库中，但用户还没有方便的方式来试用它。使用 GitHub Pages 发布这个单文件网站，无需添加服务器或运行时依赖项，即可通过公开 URL 访问。

## 让 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示词前，请检查批准设置和目标存储库。如果选择 **Approve all**，不要期待系统再次单独确认。

在 `space-quiz` 的 Copilot app 会话中发送以下提示词：

```plaintext
为此存储库准备 GitHub Pages 部署。创建一个 GitHub Actions 工作流；如有需要，先构建网站，再在更改进入默认分支后部署到 GitHub Pages。如果存储库中尚无 README，请添加一个，介绍应用以及如何在本地运行。使用这些更改创建拉取请求，并告知我链接，以及所需的 Pages 设置或权限。不要合并、启用自动合并、更改 Pages 设置或部署。停下来等待我审查。
```

## 审查工作流和拉取请求

1. 确认仅当存储库中尚无 README 时才添加 README。
2. 审查拉取请求中的更改，包括工作流的构建和部署步骤、触发条件及权限。
3. 确认工作流从默认分支部署，而不是从尚未合并的拉取请求部署。
4. 提出所需更正并审查更新后的差异。授权合并前，等待必要的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示词授权智能体合并已审查的拉取请求、更改存储库的 Pages 设置并发布网站。只有在完成审查并确认存储库和拉取请求后，才发送此提示词。批准设置可能允许这些操作直接执行，而不会再次要求确认。

将 `<PR_NUMBER>` 替换为已审查的拉取请求编号，然后单独发送以下提示词：

```plaintext
我已审查此存储库中的拉取请求 <PR_NUMBER>，并授权合并和部署。使用 GitHub Actions 启用 GitHub Pages，只有在必要的检查通过后才合并该拉取请求，并持续监控部署直到成功。请报告线上网站的最终 URL。如果你没有启用 Pages 或合并的权限，请明确告知我需要批准或执行的操作；网站上线前不要报告成功。
```

![三阶段示意图：已合并的 space-quiz 拉取请求；GitHub Actions 中成功运行的 Deploy website 工作流，包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的在线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟进 GitHub Actions 部署运行，直到成功。
2. 打开报告的 URL，确认 Space Quiz 可以正常加载。

如果智能体无法启用 Pages 或合并拉取请求，请按其提供的具体说明操作。只有部署成功且网站可以正常打开，任务才算完成。

## 总结与后续步骤

Space Quiz 现已作为在线网站发布，并且已亲自验证，而不是仅依赖智能体的报告。继续学习[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
