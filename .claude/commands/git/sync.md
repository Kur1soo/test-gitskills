---
description: 与 main 同步 — fetch + rebase，冲突时停止等用户处理
---

# /git:sync — 与 main 同步

## 1. 状态报告

```bash
git status --short && git branch --show-current && git fetch origin && git log HEAD..origin/main --oneline | head -10 && git log origin/main..HEAD --oneline | head -10
```

报告：当前分支、工作区状态、落后 origin/main 几条、领先几条

## 2. 处理未提交的工作区

工作区有未提交变更时：
1. 展示变更
2. 问用户："sync 前先 stash？（yes/no/abort）"
3. yes -> `git stash push -u -m "auto-stash before /git:sync"`
4. no/abort -> 停止

## 3. 更新本地 main

```bash
git checkout main && git pull --ff-only origin main
```

`--ff-only` 失败 -> 报告 local main 有分歧，停止（不 merge/reset）

## 4. 回到 feature 分支

```bash
git checkout <feature-branch>
```

## 5. Rebase

```bash
git rebase main
```

冲突时：
- 禁止自动用 `--theirs`/`--ours`
- 禁止未经确认就 `--abort`
- 展示冲突文件
- 建议：手动解决，然后 `git add <files>` + `git rebase --continue`
- 停止，等用户

## 6. 恢复 stash（如有）

```bash
git stash pop
```

冲突 -> 同上规则。

## 7. 最终状态

```bash
git status --short && git log --oneline -5
```

报告：新 base SHA、replay 的 commit 数、解决的冲突

## 8. Force-push 提醒

rebase 后下次推送需要 `--force-with-lease`（不用 `--force`）。

不要自动推送。告诉用户：
> 分支已 rebase。下次推送须用 `--force-with-lease`。先重跑 `/review`，再用 `/git:cp`。

## 禁止

- feature 分支上 `git pull`（会产生 merge commit）
- `git reset --hard`
- 自动解决冲突
- `git push --force`（只能 `--force-with-lease`）
