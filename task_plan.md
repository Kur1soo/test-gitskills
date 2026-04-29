# 任务计划

> 开工前必须先更新此文件。
> 格式会被 Claude 解析 — 字段名必须精确。

---

## TASK-1: <祈使标题>
- **status**: pending          <!-- pending | in_progress | done | blocked -->
- **owner**: claude            <!-- 或 human, 或 agent 名 -->
- **priority**: high           <!-- high | medium | low -->
- **depends_on**:              <!-- 任务 ID 列表，如 [TASK-0]；无则为空 -->
- **files**:
  - src/auth/login.ts          <!-- 预计修改的文件；偏离需审批 -->
  - tests/auth/login.test.ts
- **risks**:
  - 触及共享的 session middleware — 验证其他消费者不受影响
- **acceptance**:
  - [ ] POST /api/login 正确凭证返回 200
  - [ ] 错误凭证返回 401
  - [ ] 单元测试覆盖两条路径
  - [ ] 集成测试已添加
- **notes**:
  - <自由格式上下文、设计笔记、链接>

---

## TASK-2: <下一个任务>
- **status**: pending
- **owner**: claude
- **priority**: medium
- **depends_on**: [TASK-1]
- **files**: ...
- **risks**: ...
- **acceptance**: ...

---

<!--
约定：
- 任务 ID 顺序递增且不可变（TASK-1, TASK-2, ...），不要重新编号
- 每个任务对应一个 PR。超过 ~200 行时拆分为 TASK-1a / TASK-1b
- 不删除已完成任务 — 保留为审计记录，可移到底部
-->
