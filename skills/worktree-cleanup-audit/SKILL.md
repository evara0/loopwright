---
name: worktree-cleanup-audit
description: 在回收 Git 工作树前检查本地改动、独有提交、目标分支是否包含工作树提交，以及 Git 登记状态。用于判断已完成或闲置的工作树是否可以回收。审计过程只读。
---

# 工作树回收审计

使用只读 Git 命令检查指定的仓库和工作树。报告 Git 能证实的结果，分别判断任务是否完成、审查是否通过，以及是否可以执行回收。

## 确认仓库与目标

- 使用用户提供的路径。用户未提供路径时，使用当前仓库。
- 运行 `git worktree list --porcelain`，以 Git 的登记记录为准。目录名不能作为工作树登记的依据。
- 逐一解析并规范化已登记工作树的绝对路径，再做精确匹配。Windows 下考虑斜杠形式和大小写差异。识别主工作树，主工作树不可回收。
- 用户指定的路径未出现在工作树列表中时，停止并报告该路径未登记为工作树。
- 优先使用用户指定的集成分支引用。未指定时，依次尝试本地 `main` 和 `origin/main`。两者都无法解析为提交时，停止并请用户指定集成分支。

## 收集证据

按当前 shell 的引号规则运行与下列命令等效的检查。

~~~text
git -C "<repository>" worktree list --porcelain
git -C "<target>" status --porcelain=v1 --untracked-files=all
git -C "<target>" rev-parse HEAD
git -C "<repository>" rev-parse "<mainline>^{commit}"
git -C "<repository>" merge-base --is-ancestor "<target-head>" "<mainline-head>"
git -C "<repository>" log --oneline "<mainline-head>..<target-head>"
git -C "<repository>" log -1 --format=%cI "<target-head>"
~~~

`merge-base` 的退出码为 0 时，表示目标工作树的提交已包含在集成分支中。退出码为 1 时，表示尚未包含。其他退出码均视为错误并报告。

根据 Git 的工作树登记记录，报告目标是否检出分支、是否处于分离 HEAD 状态，以及是否被锁定或标记为可清理。写明检查所用的集成分支引用及其提交号。只有用户另行刷新远端引用后，才能把核对结果描述为远端当前状态。

常规 `git status` 不显示被忽略的文件。若这些文件可能包含需保留的本地数据，只用 `git clean -ndX` 等预览命令列出并汇总，避免遍历大型依赖或缓存目录。`git clean` 仅可在带 `-n` 的预览模式下使用。

## 判断能否回收

同时满足以下条件时，标记为**符合回收条件**。实际移除仍需单独授权。

- 目标是已登记的非主工作树。
- 没有已跟踪文件的改动，也没有未跟踪文件。
- 目标工作树的 `HEAD` 是所报告集成分支提交的祖先。
- `mainline..target` 范围内没有独有提交。
- 审计目标、比较基线和命令结果均已确认。

任一条件失败或未确认时，标记为**回收受阻**并逐项说明原因。报告分离 HEAD、锁定或可清理状态。如果这些状态导致证据不足或任务归属不明，维持受阻结论。

Git 祖先关系只能证明提交的包含情况。测试是否通过、审查是否完成、任务是否仍在运行，各自需要对应的证据。

## 输出审计结果

用简短的表格或列表给出以下信息。

- 目标绝对路径，以及是否为主工作树。
- 检出的分支或分离 HEAD 状态，以及锁定、可清理标记。
- 目标 `HEAD`、集成分支引用和对应提交。
- 已跟踪文件和未跟踪文件的状态。
- 独有提交及祖先关系检查结果。
- 被忽略文件中需要留意的本地数据风险（如已检查）。
- 审计结论和受阻原因。

符合回收条件时，列出下方命令，并将占位符替换为已核实的绝对路径。

~~~text
git worktree remove -- "<absolute-target-path>"
~~~

该命令由用户自行执行，或在明确授权后交给收尾流程执行。本 Skill 只提供命令。删除分支和运行 `git worktree prune` 各自需要相应的证据和明确请求。

## 禁止操作

审计期间禁止执行 `fetch`、`pull`、`checkout`、`switch`、`merge`、`rebase`、`reset`、`restore`、`stash`、实际清理文件、`prune`、移除工作树、删除分支、`commit`、`push` 或编辑仓库文件。
