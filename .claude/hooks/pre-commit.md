# pre-commit — 提交前检查

作为 `/git:cm` 的一部分执行。

## 检查清单

- [ ] 分支为 feature/fix/refactor/chore/docs/test（非 `main`/`master`）
- [ ] `git diff --staged` 逐文件审查
- [ ] diff 中无密钥
- [ ] 无调试代码：`console.log`、`print(`、`debugger`、`dbg!`、`// TODO: remove`
- [ ] 无无关变更（仅当前任务范围的文件）
- [ ] 无构建产物（`dist/`、`build/`、`node_modules/`...）
- [ ] Commit message：
  - [ ] Conventional Commit 格式 `<type>(<scope>): <subject>`
  - [ ] 祈使语气
  - [ ] subject <= 72 字符
  - [ ] 有 `task_plan.md` 时关联 Task ID

## Hook 集成（settings.json）

`.claude/settings.json` 的 `PreToolUse` hook 拦截 `Bash(git commit:*)`：
1. 检查分支保护
2. 扫描暂存 diff 中的密钥
3. 任一失败即阻断

这是额外校验层。规则以 SKILL.md 为准。

## 禁止

- 不检查就 `git add -A`/`git add .`
- amend 已 push 的 commit
- `--no-verify` 跳过 hooks（除非用户亲自输入）
- 提交未有意暂存的文件
