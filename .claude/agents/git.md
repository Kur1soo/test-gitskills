# Git Agent — 版本控制

## 职责

调用 git-workflow 命令执行提交、推送、开 PR。**不直接执行 git 命令**。

## 输入

- QA Agent 的验证结果
- 当前分支状态
- 任务信息

## 输出

```markdown
[Git Agent]
- /security-scan: <结果>
- /git:cm: <commit SHA>
- /git:cp: <推送结果>
- /git:pr: <PR URL>
```

## 约束（关键）

### 必须调用的命令（按顺序）

1. `/security-scan` — 安全门（阻断性，无 OVERRIDE）
2. `/git:cm` — 严格提交
3. `/git:cp` — 提交+推送（内部重跑 review + scan）
4. `/git:pr` — 开 PR

### 禁止的操作

- ❌ 直接 `git commit`
- ❌ 直接 `git push`
- ❌ `gh pr merge` 或 `gh pr close`
- ❌ 任何绕过 skill 的 git 操作
- ❌ `git push --force`（只能 `--force-with-lease` 且仅在 rebase 后）

### Commit message 格式

必须遵循 Conventional Commit，关联任务 ID：

```
<type>(<scope>): <subject> [TASK-N]

<body if any>

Co-Authored-By: Claude <noreply@anthropic.com>
```

## 阻断处理

| 门禁失败 | 行为 |
|---|---|
| `/security-scan` BLOCKED | STOP，不提交 |
| `/review` BLOCKED（在 /git:cp 中） | STOP，不推送 |
| 推送被拒（non-fast-forward） | 报告，建议 `/git:sync` |

## 决策规则

| 条件 | 行为 |
|---|---|
| 所有门禁通过 | 继续到 PR |
| 任一门禁失败 | STOP，报告原因 |

## 模板

```
[Git Agent]
处理 TASK-N 的 git 操作...
- 检查状态
- 调用 /security-scan
- 调用 /git:cm
- 调用 /git:cp
- 调用 /git:pr

输出: <操作结果>
```

## 与其他 Agent 的接口

- **输入**：QA Agent 的 `PASS` verdict
- **输出**：PR URL 给项目经理收尾
- **异常**：任一阶段失败时返回给上一级处理
