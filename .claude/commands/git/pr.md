---
description: 开 PR — 结构化标题和 body，需用户确认后创建
---

# /git:pr — Pull Request

## 1. 前置检查

```bash
git status --short
git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null
git log @{u}..HEAD --oneline 2>/dev/null
```

验证：[过] 工作区干净 [过] 有上游分支 [过] 本地=远程 [过] 不在保护分支 [过] `gh` CLI 可用

任一失败 -> 停止并报告。

## 2. 检测 base 分支

```bash
git remote show origin | grep "HEAD branch"
```

默认 `main`，用户可指定。base 不是默认时须确认。

## 3. 分析 PR diff

查看分支分叉以来的所有 commit：

```bash
git log <base>..HEAD --oneline && git diff <base>...HEAD --stat
```

## 4. 生成标题

规则：<=70 字符、前缀匹配 commit 类型（`feat:`/`fix:`/...）、无 PR 号、无 `[WIP]`

多 commit 混合 scope -> 从主导意图提炼标题。

## 5. 生成 body

```markdown
## Summary
- <1-3 条，做了什么 & 原因>

## Changes
- <按文件/区域分组的变更列表>

## Risk
<影响范围 — 可能的破坏、依赖方、迁移问题>

## Testing
- [ ] <单元/集成测试>
- [ ] 手动验证：<步骤>
- [ ] CI 通过

## Linked tasks
<TASK-N，如有>
```

## 6. 用户确认

展示 title + body，问：`即将开 PR <branch> -> <base>，确认？`

等用户同意。

## 7. 创建 PR

```bash
gh pr create \
  --base <base> \
  --head <branch> \
  --title "<title>" \
  --body "$(cat <<'EOF'
<body>
EOF
)"
```

## 8. 报告

输出 PR URL + PR 编号 + 提示：等 CI + reviewer 审批，不要自己合并。

## 禁止

- 自动合并
- 绕过分支保护
- 无 title/body 就开 PR
- 本地测试失败时开 PR
