---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "查看存储库说明、添加文档规范，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务有特定做法，就应向 Copilot 提供相关指导。[说明文件][instruction-files]不仅描述想要什么代码，也会说明代码应如何组织。现在已经构建了筛选功能，接下来查看 Copilot 使用的说明、添加文档规范，并将其应用于代码。

本课将：

- 查看存储库说明和按路径限定的说明文件如何提供给智能体。
- 更新说明文件，确保遵循编码规范。
- 了解说明文件对代码的影响。

## 场景

Tailspin Toys 制定了一些开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如果有可注入的 `db` 参数，也要说明。
- 可复用的 Astro 组件应说明其 `Props` 契约；相关代码更改时应同步更新注释。
- 保留现有格式和 lint 指南。

通过说明文件为 Copilot 提供正确的信息，确保它按这些实践完成任务。

## 说明文件

自定义说明可为 Copilot 提供上下文和偏好，帮助它理解代码风格和要求。可以指定编码规范、库的使用方式，甚至希望添加的注释类型。可以创建适用于整个存储库的说明，也可以为特定文件类型或任务提供说明。

说明文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个说明文件。内容应是适用于大多数请求的项目信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的说明文件。

> [!NOTE]
> 不同环境支持的其他说明格式可能不同。使用特定格式前，请查看[自定义说明支持参考][custom-instructions-support]。

## 查看项目中的自定义说明文件

入门项目已包含一组说明文件。先查看已有内容，再进行更改，以便了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 查看文件中的项目简介和编码指导。这些说明适用于在此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并查看其中内容。这里有针对 Astro 文件、Drizzle 数据层、测试等的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用 glob 模式指定适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向的其他说明文件和项目文件。这种方式可以将大型说明拆分成可复用的小文件，并提供可供 Copilot 参考的示例。

## 根据团队指南更新说明文件

现有文件已经打下良好基础，但仍有不足。修改核心 `copilot-instructions.md`，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，大约位于第 35 行。
2. 在该部分末尾添加以下项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话启动时加载存储库说明。保存更新后的说明后，退出并恢复筛选对话，让 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指导：

   ```plaintext
   我们刚刚更新了说明和代码指导。请更新你生成的代码，使其符合这些指导。
   ```

4. 输入 `/diff`，查看已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结与后续步骤

你已了解 Copilot CLI 如何从说明文件获取上下文，并将新规范应用于功能代码。具体来说，你：

- 查看了存储库说明和按路径限定的说明文件如何提供给智能体。
- 更新了说明文件，确保遵循编码规范。
- 了解了说明文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot：说明文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
