# GitHub Stacked PR 演示

这个仓库展示 GitHub 原生堆叠式 PR。把有依赖的改动拆成多层后，每层有自己的 diff、检查和评审入口。评审可以分别进行，合入从底层开始。

## 本仓库的 Stack #3

| 层级 | PR | 源分支 | 目标分支 |
| --- | --- | --- | --- |
| 1 · 底层 | [#1 定义队列条目数据模型](https://github.com/649956073/stacked-pr-demo/pull/1) | `codex/stack-data-model` | `dev` |
| 2 · 上层 | [#2 基于数据模型描述队列视图](https://github.com/649956073/stacked-pr-demo/pull/2) | `codex/stack-queue-view` | `codex/stack-data-model` |

打开 **PR #2**，可以从 PR 顶部的 **Stack map** 查看两层关系并在它们之间跳转。打开 **Files changed**，可以查看上层相对于数据模型分支新增的内容。两条演示 PR 都保留为开放的草稿，便于反复查看。

## 在 GitHub 上怎么配置

堆叠式 PR 在 **Pull requests** 页面创建。这个演示仓库没有为堆叠功能单独配置分支规则集。

1. 推送第一层分支，创建 PR，**base** 选目标分支 `dev`，**compare** 选 `codex/stack-data-model`。
2. 从第一层分支创建并推送第二层分支。创建第二条 PR 时，**base** 选 `codex/stack-data-model`，**compare** 选 `codex/stack-queue-view`。
3. 创建时选择 **Create stack**。已有两条 PR 时，可以通过 GitHub 识别分支链后显示的推荐横幅预览并确认链接。
4. 打开任一 PR，确认 GitHub 显示堆叠层级和可跳转的 **Stack map**。

本仓库先创建了两条草稿 PR，再通过 GitHub Stacks REST API 按 **#1 → #2** 的顺序链接。网页创建、CLI 链接和 REST API 是同一原生功能的不同入口。[GitHub 网页创建指南](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-stacked-pull-requests) · [Stacks API 说明](https://docs.github.com/en/pull-requests/reference/stacked-pull-requests-apis-and-webhooks)

## 页面截图

下图为 GitHub 官方的 **Stack map** 界面示例。本仓库的两层关系可在 [PR #2](https://github.com/649956073/stacked-pr-demo/pull/2) 查看。[截图来源](https://blog.github.com/changelog/2026-07-30-stacked-pull-requests-are-now-in-public-preview/)

![GitHub 官方截图，PR 详情页中的 Stack map](https://blog.github.com/media/changelog/stacked-pull-requests-are-now-in-public-preview/0937148e-b9fd-4f5c-849a-8bc4499ea838.png)

如需对照同一目标分支上等待合入的 PR，参见 [Merge Queue 演示](https://github.com/649956073/merge-queue-demo#readme)。
