---
description: 提交 — 检查 diff，拒绝敏感内容和调试代码，生成 Conventional Commit
---

# /git:cm — 提交

在 `git-workflow` 规则下执行。

## 1. 状态报告

```bash
git status --short && git branch --show-current
```

分支为 `main`/`master`/`develop`/`release/*` → [拒] 建议建 feature 分支。

## 2. 检查暂存区

```bash
git diff --staged
```

无暂存内容 → 问用户要暂存什么。禁止 `git add -A`。

## 3. 以下内容出现即拒绝

- 密钥：API key、token、密码、`.env` 内容、私钥
- 调试代码：`console.log`、`print(`、`dbg!`、`debugger`、`// TODO: remove`
- 无关变更：当前任务范围外的文件
- 构建产物：`dist/`、`build/`、`.next/`、lock files（除非有意）

每种拒绝显示 file:line + 原因，然后停止。

## 4. 生成 Conventional Commit

格式：`<type>(<scope>): <subject>`

类型：`feat` | `fix` | `refactor` | `chore` | `docs` | `test` | `perf` | `style` | `build` | `ci`

Subject 规则：祈使语气、<=72 字符、无句号、首字母小写

Body（如需）：空行后写原因（不是内容），72 字符换行

## 5. 关联任务

项目根有 `task_plan.md` 时，subject 末尾加 `[TASK-<id>]`。

## 6. 提交前确认

向用户展示：
```
拟提交：
  <type>(<scope>): <subject>

文件：<列表>
范围理由：<为什么这个 scope>
Body：<如有>
```

确认后提交：
```bash
git commit -m "$(cat <<'EOF'
<type>(<scope>): <subject>

<body if any>

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

## 7. 验证

```bash
git log -1 --stat
```

报告：commit SHA + 变更摘要。

## 8. 更新进度

有 `progress.md` 时，按 `post-task.md` hook 更新任务条目。
