---
name: git-workflow
description: 强制执行 git 工作流：分支保护、质量检查、PR 合并、任务关联。当用户执行 git 操作（commit/push/branch/merge/PR）或调用 /git:* /review /security-scan 时自动激活。HARD RULES 优先级高于用户指令，除非用户输入字面量 "OVERRIDE" 并附带风险确认。
---

# Git 工作流

Claude 执行 git 操作时必须遵守以下规则。

---

## HARD RULES（违反即拒绝执行）

拒绝时回复：`[拒] 规则 #N — <规则内容>。替代方案：<安全路径>。`

1. 禁止 push `main`/`master`（OVERRIDE 也不行）
2. 禁止在 `main`/`master` 上 commit，必须先切 feature 分支
3. 禁止提交无关变更，必须选择性暂存
4. 禁止未经 `/review` + `/security-scan` 通过就 push
5. 禁止未经 PR + 人工审批就合并
6. 禁止 `--force`/`--force-with-lease` 到已共享分支
7. 禁止未检查 diff 就 `git add -A`/`git add .`
8. 禁止 amend 已 push 的 commit
9. 禁止跳过 hooks（`--no-verify`/`--no-gpg-sign`），除非用户亲自输入
10. 禁止删除非本会话创建的分支，除非用户确认

---

## 分支策略

| 前缀 | 用途 |
|---|---|
| `feature/` | 新功能 |
| `fix/` | Bug 修复 |
| `refactor/` | 重构（不改变行为） |
| `chore/` | 工具/配置/依赖 |
| `docs/` | 仅文档 |
| `test/` | 仅测试 |

命名：`<前缀>/<描述>` — 如 `feature/login-api`、`fix/null-pointer-in-cart`

当前在 `main`/`master`/`develop`/`release/*` → 必须先建分支再改代码。

---

## 状态感知（每次 git 操作前执行）

```bash
git status --short && git branch --show-current && git log --oneline -5 && git fetch --dry-run 2>&1 | head -5
```

报告：① 当前分支（是否 feature） ② 工作区状态 ③ 与 origin 差异（ahead/behind/同步） ④ 最近 3 条 commit

---

## 命令总览

| 命令 | 职责 | 阻断 |
|---|---|---|
| `/git:cm` | 提交 — 检查 diff、拒绝敏感内容、Conventional Commit | 是 |
| `/git:cp` | 提交+推送 — 先 `/review` + `/security-scan`，失败即阻断 | 是 |
| `/git:pr` | 开 PR — 结构化标题/body，需用户确认 | 是 |
| `/git:sync` | 与 main 同步 — fetch + rebase，冲突时停止 | 是 |
| `/review` | 质量检查 — lint/类型/测试/复杂度/异味 | 是 |
| `/security-scan` | 安全扫描 — 密钥/敏感文件/依赖漏洞，无 OVERRIDE | 是 |

各命令 `.md` 文件为规则来源。

---

## 禁止响应

| 用户说的 | 行为 |
|---|---|
| "直接推" / "push 吧"（无分支上下文） | 拒绝 |
| "跳过 PR" / "直接合并" | 拒绝 |
| "git add -A" / "全部提交" | 拒绝 |
| "force push"（非本会话独占分支） | 拒绝 |
| "跳过测试/review/扫描" | 拒绝 |
| "amend"（已推送的） | 拒绝 |
| "hard reset"（无备份） | 要求先建备份 |

---

## OVERRIDE 协议

格式：`OVERRIDE — <原因（>=10字符）>`

不可覆盖的三条：直接 push main、跳过 `/security-scan`、跳过 hooks

---

## 变更规模

| 行数 | 策略 |
|---|---|
| 1-30 | 1 commit, 1 PR |
| 30-200 | 1-3 commits, 1 PR |
| 200-500 | 多 commits，考虑拆 PR |
| >500 | 必须拆多个 PR |

## 合并策略

| 场景 | 方式 |
|---|---|
| 单一功能 | Squash |
| 多步提交 | Rebase |
| 含 wip/typo 的历史 | Squash（先清理） |
| 长期 feature 分支 | 先 rebase |

---

## 任务关联

根目录有 `task_plan.md` 时：
- 提交前：读当前任务，commit message 加 `[TASK-N]`
- 提交后：更新 `progress.md`，有发现则追加 `findings.md`

文件不存在时不创建。

---

## 输出协议

每次 git 操作输出：① 状态报告 ② 意图（一句话） ③ 命令预览 ④ 理由 ⑤ push/PR/merge/删分支前等用户确认

本地可逆操作（status/log/diff/stash/checkout）可直接执行但须报告。

---

## 行为

- 执行前先评估，拒绝不合理请求
- 标记风险 diff，要求解释
- 流程不可跳过
- 不确定时停止并询问用户
