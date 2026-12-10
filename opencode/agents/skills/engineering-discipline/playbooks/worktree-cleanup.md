# Worktree and simulator cleanup（worktree 与模拟器清理）

本环境适配：对应物是 `git worktree list` / `git worktree remove` / `git worktree prune`，以及 DSH 建出来的任务 worktree。路径一律从 `git worktree list` 读，不手打。

## 步骤

1. 先快照与审计。记下 `df -h /`，列出 `git worktree list`，按大小、年龄、合并状态、未提交改动、PR 状态、最近一次碰过它的会话分类，给出建议桶。没有 `-b` 这类参数时，用当前主干判断 MERGED；PR 指向别的分支时手动指定 base。手打的 `myrepo-worktrees/x` 会漏掉真实路径，所以路径必须来自命令输出。会话扫描慢，放后台。
2. **建议桶是建议，不是许可。** 被 pin 的、正在用的会话才是真实依据。从用户或侧栏拿到这个集合，逐个候选交叉核对。工具曾把用户 pin 过的 worktree 标成 safe，所以 pin 集合优先。
3. 删之前核实使用情况。对每个「最近有会话」的行、或任何你存疑的，派子 Bot 读会话记录，报告该会话是否被 pin、是否还在进行、碰到哪些 worktree（guard-the-context-window，记录是批量文本）。被 pin 的会话会从后台子 Bot 往兄弟 worktree 里派生实验与复现树，那些即使名字从没出现在侧栏，也是在用。
4. 不可逆损失面前停下。`wip:N` 是 N 个已跟踪的未提交改动：先展示 diff 再要决定，因为删除干净的 worktree 能从分支恢复，未提交的活删了就没了。`scratch:N` 是未跟踪的一次性文件，可以丢，但要列出文件名。干净 + 已合并 + 没在用才继续；`wip` 与「在用」停下问。
5. 清理确认过的集合：逐个 `git worktree remove --force <path>`。目录若被忽略的构建产物撑住没删掉，`rm -rf` 后 `git worktree prune`。分支引用还在，commit 不会丢。用 `df -h /` 和重新列一遍确认。
6. 模拟器与其他可回收项。模拟器通常是下一个大头。按平台清理不可用的运行时与设备克隆，再清构建缓存（DerivedData、DeviceSupport 之类）。包缓存（pnpm、uv、brew、yarn）只清用户没说要留的。

这是唯一一个删除用户状态、又没有代码评审兜底的 playbook，所以上面这些门禁就是评审。

**Reply**：`df -h /` 前后与回收的空间、清掉了哪些 worktree、每个留下的用一行说明原因（被哪个会话在用，或有未提交改动）。