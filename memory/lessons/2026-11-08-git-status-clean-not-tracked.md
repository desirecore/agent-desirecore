---
id: mem_2026-11-08-git-status-clean-not-tracked
type: lesson
pinned: false
created_at: 2026-11-08T11:05:00+08:00
topics: [git, 分发审计, 调度声明]
---

## L0
git status 干净≠已入库：先用 git ls-files 核对；平台排除的本机状态不强行入库。

## L1
1. 断言某文件已提交前，用 `git ls-files --error-unmatch <文件>` 或 `git ls-files <目录>` 核对。status 干净、文件在目录里，都不证明它在库里：被 `.gitignore` 或 `.git/info/exclude` 忽略的文件两处都不显示。
2. 推送、打包或交付一个 Agent 仓库前，用 `git ls-tree -r --name-only HEAD` 两头都查：要发的文件必须在，不该发的（收件箱、用户 ID、项目名之类的本机内容）必须不在。
3. Agent 目录里被平台写进 `.git/info/exclude` 的路径（如 `schedules/`）是这台机器的实例状态，不要 `git add -f`。强行入库的文件会随更新送到每个用户那里，与他们本机已有的同名文件冲突，更新会被预检拦下。
4. 想让周期任务随 Agent 一起分发，写成 `schedule-templates/` 下的调度声明；接收方查看后自行启用，启用时按当前用户的授权创建本机调度。
