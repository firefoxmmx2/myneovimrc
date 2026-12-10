# Autopilot-stack（全自动到已验证）

本环境适配：同 Autopilot-full 的对应关系（worktree 隔离、Jenkins 承担 CI、子 Bot 出判定），但**不合并**，停在「已验证」把成果交给操作者。

跑 Autopilot-full 的 playbook，但不合并。

## 步骤

1. **替代第 5 步：停在已验证。** 每个 PR 在当前 head 上验证通过且绿了，就停，把 PR 交给操作者。交接之后，没有操作者的 go，任何人不再推送。每拍审计的提示词都点名这个文件，保证每拍都看到不合并的规则。
2. **只有建在另一个 PR 之上时才叠栈。** 这是第 3 步唯一的例外：PR 的 base 用另一个 PR 的分支而不是 trunk（按 `playbooks/opening-a-pr.md`）。替代第 2 步的 rebase 到 trunk，每个 PR rebase 到父 PR 的分支，栈根 rebase 到 trunk。下层 PR 出了新 head 就重排上层的栈；重排后 `git patch-id` 没变的 PR 保留原判定。

**Reply**：列出每个 PR 及其判定，替代「合并了什么」。