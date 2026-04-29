# pre-task — 任务开始前

Claude 改代码前必须完成以下检查。

## 检查清单

- [ ] 读 `task_plan.md` — 选下一个 `status: pending` 且 `depends_on` 全满足的任务
- [ ] 读 `progress.md` — 确认任务不是 `in_progress` 或 `done`
- [ ] 读 `findings.md` — 查同区域的历史 bug/决策
- [ ] 状态报告：`git status --short && git branch --show-current`
- [ ] 工作区有未提交变更 -> 停止，问用户
- [ ] 在 `main`/`master` -> 建分支：`git checkout -b <type>/<task-id>-<short-name>`
- [ ] `progress.md` 中标记任务 `in_progress`
- [ ] 向用户报告：任务 ID、预计改哪些文件、风险等级（低/中/高）

## 禁止

- 做非声明的任务
- 改声明范围外的文件（除非用户批准）
- 不读 `findings.md`
