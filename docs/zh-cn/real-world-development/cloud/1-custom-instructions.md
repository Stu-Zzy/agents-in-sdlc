---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务有特定做法，或者 Copilot 需要了解背景信息，就应确保它能访问相关上下文。[说明文件][instruction-files]可以为 Copilot 提供指导，让它不仅理解要做什么，也明白应该如何完成。

本练习将：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义说明及按路径限定的说明文件提供给 Copilot。
- 向 `.github/copilot-instructions.md` 添加一项新的存储库级规范。

> [!NOTE]
> 与 VS Code 和 CLI 练习路径不同，这里不会演示提示词的前后效果。Copilot 云智能体会异步处理 GitHub 议题，因此难以实时并排展示影响。稍后审查云智能体创建的拉取请求时，可以看到说明文件的作用。

## 说明文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层必须始终有单元测试。
- UI 应采用暗色模式，并呈现现代风格。
- 应使用 TSDoc 文档注释为代码添加说明。
- 每个文件开头都应添加一段注释，介绍文件的用途。

使用说明文件确保 Copilot 获得正确的信息，并遵循这些实践完成任务。

### 自定义说明

自定义说明可提供上下文和偏好，帮助 Copilot 理解代码风格和要求。可以指定编码规范、库的使用方式，以及喜欢的注释类型。可以创建适用于整个存储库的说明，也可以为特定文件类型或任务提供说明。

说明文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个说明文件。内容应是适用于大多数聊天或 CLI 请求的项目信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型创建的文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，说明文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他规范的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

关于如何编写说明文件，可以进行更深入的讨论。入门项目中的示例展示了常见做法。概括来说：

- 在 `copilot-instructions.md` 中集中说明项目级信息，例如项目内容、结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（例如单元测试、Astro 组件和数据层）或特定任务提供指导。
- 使用自然语言，确保说明清晰，并提供代码示例，展示正确和错误的写法。

编写和使用 AI 的方式没有唯一标准。通过尝试，找到适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一组完善的说明文件。查看本项目中的文件时，会发现其中涵盖了许多任务类型，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面提供的方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相应课程会在需要时介绍这些功能。
>
> 需要模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中收集了说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

花些时间查看此存储库附带的说明文件：核心文件 `copilot-instructions.md`，以及用于不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 中留意嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并查看其中内容。这里有针对 Astro 文件、Drizzle 数据层、测试等的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用 glob 模式指定适用的文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件会应用这些说明。
5. 查看此项目中创建单元测试时需要遵循的说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。注意其中指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明拆分成可复用的小文件，并指向生成代码时可参考的示例。（这些路径是相对于说明文件所在位置，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目的编码规范，但尚未要求代码中包含文档。接下来将添加 TSDoc 文档注释和文件级注释块的规则。

## 添加新的存储库规范

接下来要做的唯一编辑，是添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释块。稍后在本练习路径中分配议题后，云智能体会遵循这项规范。

开始编辑前，先创建一个分支。（云智能体会读取议题目标分支中的说明，但这里仍会先提交更改。）

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加编码规范，以便改进代码建议。

1. 再次打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常接近第 27 行。注意其中记录了项目编码规范，但尚未要求在代码中添加文档，这也是生成的辅助函数没有文档注释的原因。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 添加文件级注释块和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可在存储库级别（`.github/copilot-instructions.md`）创建全局说明，也可使用 `*.instructions.md` 为特定语言、文件类型或任务提供指导。项目级标准（例如文档注释规则）适合放在存储库级说明文件中。

## 提交、推送并合并说明更新

云智能体会读取议题目标分支中的说明。在下一课将议题分配给 Copilot 时，它会从 `main` 创建分支，因此必须先将说明更新合并到 `main`，云智能体才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求，并合并。这样，云智能体在后续课程处理议题时就能读取这些说明。

> [!TIP]
> 如果希望直接在 `main` 分支上完成此练习，可以跳过创建分支，直接提交到 `main`。此处创建分支是为了模拟真实项目的处理方式。

## 总结与后续步骤

你已了解 Copilot 如何从项目说明文件中获取上下文，并向 `.github/copilot-instructions.md` 添加了存储库级规范。接下来几课将看到云智能体创建的拉取请求如何遵循该规范。

下一步，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 响应的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
