# post-task — 任务完成后

任务最终 commit/push 完成后执行。

## 检查清单

- [ ] 更新 `progress.md`：任务从 `in_progress` -> `done`，附 commit SHA + PR URL（如有）+ 完成时间
- [ ] 以下情况追加 `findings.md`：
  - 遇到可能重复出现的 bug 模式
  - 做了非显而易见的设计决策（记录理由）
  - 引入或偿还了技术债
  - 发现了未记录的约束
- [ ] 验证 `task_plan.md` 中的验收标准已满足
- [ ] PR 已开：确认等待 review 中（不自动合并）
- [ ] 向用户报告：任务 ID + 标题、改了什么（1-2 句）、PR URL 或 commit SHA、下一个任务 ID

## findings.md 条目格式

```markdown
### <YYYY-MM-DD> — <标题>
**Context:** task TASK-N, file path/to/file.ts
**What:** <bug 模式、决策或约束>
**Why it matters:** <重复犯错/忽略此事的后果>
```

条目保持 3-5 行。每次任务开始时会被重读。

## 禁止

- 测试未通过或 PR 未就绪就标记 `done`
- 自动合并 PR
- 非显而易见的 bug 不记到 `findings.md`
- 未经用户确认就在同一会话开始下一个任务
