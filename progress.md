# 进度跟踪

> 每个任务的状态。Claude 每次 commit/push 后更新。
> 格式：`TASK-ID: status — 分支 — commit SHA — PR URL — 时间戳`

---

## In progress

(none)

## Pending

- TASK-1: pending
- TASK-2: pending — blocked_by: TASK-1

## Done

(none yet)

## Blocked

(none)

---

<!--
状态值：pending | in_progress | done | blocked

格式示例：
- TASK-1: in_progress — feature/login-api — 1a2b3c4 — — 2026-04-29T10:30:00Z
- TASK-1: done        — feature/login-api — 9f8e7d6 — https://github.com/org/repo/pull/42 — 2026-04-29T14:15:00Z
-->
