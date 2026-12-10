# Opening a PR（开 PR）

本环境适配：有 PR 系统就用平台接口开 ready PR；没有就用 `present` 交付产物，并在群里按下面六段式汇报。六段内容不变。

每个其他 playbook 结束时调用。

## 步骤

1. 在 trunk 拉出的 git worktree 里工作，无关的活别混进来。
2. rebase 成小的、可独立落地的 commit。
3. commit 前按「去噪」口径过一遍 diff：删掉废话注释、临时日志、调试残留。
4. 标题：`type(scope): subject`，有真正承载这次改动的符号时把它写进去。
5. 正文是一分钟简报，40 行以内，按顺序用这六个 `##` 标题，空着就删掉：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（只写评审者否则会问的被拒备选）、`## Blast Radius`、`## Verification`。
6. 后续项按 base 分支叠栈。PR 开成 ready（不要 draft）；没有 PR 系统就用 `present` 交付并附同一份正文。开 PR 本身不启动盯梢。

**Reply**：PR/交付物链接或路径，加上正文要点。