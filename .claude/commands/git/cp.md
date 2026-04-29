---
description: 提交+推送 — 先执行 /review 和 /security-scan，失败即阻断
---

# /git:cp — 提交 + 推送

质量检查 -> 提交 -> 推送。任一检查失败即中断。

## 1. 状态报告

```bash
git status --short && git branch --show-current && git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null || echo "no upstream"
```

## 2. 前置检查（按顺序，遇错即停）

### 2a. 分支检查
当前分支 in {`main`, `master`, `develop`, `release/*`} -> 停止

### 2b. `/review`
调用 `/review`，verdict 为 `BLOCKED` -> 停止，展示结果

### 2c. `/security-scan`
调用 `/security-scan`，verdict 为 `BLOCKED` -> 停止，展示结果

此命令无 OVERRIDE。用户想绕过须手动 commit + push。

## 3. 执行 `/git:cm`

委托给 commit 命令。失败则停止。

## 4. 推送

首次推送：`git push -u origin <branch>`
后续推送：`git push`

推送被拒（non-fast-forward）：
- 禁止自动 `--force`
- 报告拒绝原因
- 建议：先 `/git:sync` rebase，再重试

## 5. 验证

```bash
git log origin/<branch> -1 --oneline
```

报告：推送的 commit SHA + 远程分支 URL + 建议下一步（无 PR 则 `/git:pr`）
