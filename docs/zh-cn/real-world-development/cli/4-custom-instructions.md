---
title: "第 4 课 - 使用自定义说明指导 Copilot"
description: "探索存储库说明、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果某项任务必须按特定方式完成，就要确保 Copilot 能访问相应指导。[说明文件][instruction-files]不仅说明你希望代码实现什么，也说明代码应该如何组织。现在已经完成筛选功能，接下来将探索 Copilot 使用的说明、添加文档标准，并将其应用于代码。

本课将学习：

- 了解存储库说明和路径范围说明文件如何传递给智能体。
- 更新说明文件，确保遵循编码标准。
- 了解说明文件对代码的影响。

## 场景

Tailspin Toys 和优秀的软件开发团队一样，制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值（如有可注入的 `db` 参数也要说明）。
- 可重复使用的 Astro 组件应记录其 `Props` 接口要求，并在相关代码更改时同步更新注释。
- 保留现有格式和 lint 指南。

通过使用说明文件，可以确保 Copilot 了解这些实践要求，并据此完成任务。

## 说明文件

自定义说明可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和要求。它可以指导 Copilot 提供更符合需求的建议和代码片段。你可以指定偏好的编码约定、库，甚至希望添加的注释类型。可以为整个存储库创建说明，也可以针对特定文件类型创建任务级上下文。

说明文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库向 Copilot 发出请求时，都会发送这个单一说明文件。它应包含对大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他说明格式及其支持情况会因环境而异。依赖特定格式前，请参阅[自定义说明支持参考][custom-instructions-support]。

## 浏览本项目中的自定义说明文件

起始项目中已包含一组说明文件。在进行更改前，先浏览现有内容，了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，注意项目简介和编码指导。此说明适用于在此存储库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意 Astro、Drizzle 数据层、测试等方面的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意 `applyTo` 字段，它设置 glob 以指定适用文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它链接到的其他说明文件和项目现有文件。通过这种方式，可以将较大的说明集拆分成更小的可复用文件，并为 Copilot 提供生成代码时可参考的示例。

## 更新说明文件以符合团队指导

现有文件已经是很好的起点，但仍有缺失。现在修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 中包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常在第 35 行附近。
2. 添加以下内容作为最后一条项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库说明。保存说明文件后，退出并恢复筛选会话，这样 Copilot 就能在保留功能上下文的同时加载新的指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中，恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认这些注释准确描述代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何读取说明文件中的上下文，并将新的标准应用于功能。具体来说，你：

- 浏览了存储库说明和路径范围说明文件如何传递给智能体。
- 更新了说明文件，确保遵循编码标准。
- 查看了说明文件对代码的影响。

接下来，[自定义并运行 `quality-checks` 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot — 说明文件及其他资源合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
