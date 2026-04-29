---
description: 自动开发流程 — Planner → Dev → Reviewer → QA → Git。所有 agent 受 git-workflow skill 约束。
---

# /auto-dev — 自动开发流程

启动一个完整的开发循环，Claude 作为"项目经理"协调多个 agent 角色。

## 前置条件

- 项目根目录存在 `task_plan.md`（见 templates/task_plan.md）
- `.claude/skills/git-workflow/SKILL.md` 已激活
- Git 仓库已初始化

## 执行流程

### 阶段 0：项目经理初始化

1. 读取 `task_plan.md`，找到下一个 `status: pending` 且无 `depends_on` 阻塞的任务
2. 读取 `progress.md`，确认任务未被接管
3. 读取 `findings.md`，扫描相关风险
4. 向用户报告：
   ```
   准备执行 TASK-N: <标题>
   预计影响文件: <列表>
   风险等级: <low/medium/high>
   依赖任务: <无或列表>
   是否继续？(yes/no)
   ```
5. 等用户确认

### 阶段 1：Planner Agent（任务拆解）

**职责**：把高层任务拆解为可执行步骤

1. 分析任务描述 + acceptance criteria
2. 拆解为 3-7 个具体步骤
3. 输出格式：
   ```markdown
   ## 执行计划
   - [ ] 步骤 1: <做什么>
   - [ ] 步骤 2: <做什么>
   ...
   ```
4. 标记任务 `in_progress` 在 `progress.md`

### 阶段 2：Dev Agent（实现）

**职责**：按计划实现，受 git-workflow skill 约束

**约束**：
- 只改执行计划中列出的文件
- 每改一个文件前：报告改动原因
- 改完后：自测（跑相关测试）

**输出**：
```
[Dev Agent]
- 修改 src/auth.ts: 添加 login 函数
- 修改 tests/auth.test.ts: 添加 3 个测试用例
- 自测结果: ✅ 3 passed
```

### 阶段 3：Reviewer Agent（代码审查）

**职责**：静态审查 + 调用 `/review` 命令

1. 读取所有改动文件
2. 检查：
   - 逻辑正确性
   - 风格一致性
   - 潜在 bug
   - 安全问题
3. 调用 `/review`（执行质量门）
4. 输出结论：
   ```
   [Reviewer Agent]
   静态审查: ✅ 逻辑正确，风格一致
   /review: PASS
   Verdict: APPROVED
   ```

### 阶段 4：QA Agent（测试）

**职责**：验证 acceptance criteria

1. 逐条检查 `task_plan.md` 中的 acceptance
2. 运行完整测试套件
3. 如有手动测试步骤，列出供用户执行
4. 输出结论：
   ```
   [QA Agent]
   - ✅ POST /api/login 返回 200（有效凭证）
   - ✅ 返回 401（无效凭证）
   - ✅ 单元测试覆盖
   - ⚠️  集成测试待人工验证（见下文步骤）
   Verdict: PASS
   ```

### 阶段 5：Git Agent（提交 & PR）

**职责**：调用 git-workflow 命令，**不能**直接执行 git

**必须**调用：
- `/security-scan`（阻断性）
- `/git:cm`（严格提交）
- `/git:cp`（推送）
- `/git:pr`（开 PR）

**禁止**：
- ❌ 直接 `git commit`
- ❌ 直接 `git push`
- ❌ `gh pr merge`
- ❌ 任何绕过 skill 的操作

**输出**：
```
[Git Agent]
- /security-scan: PASS
- /git:cm: commit 1a2b3c4
- /git:cp: pushed to origin/feature/TASK-N-...
- /git:pr: opened https://github.com/.../pull/42
```

### 阶段 6：项目经理收尾

1. 更新 `progress.md` → 任务标记 `done`
2. 如有发现，追加到 `findings.md`
3. 报告最终状态：
   ```
   === TASK-N 完成 ===
   Commit: 1a2b3c4
   PR: https://github.com/.../pull/42
   状态: 等待人工审查
   下一个任务: TASK-M (pending)
   ```

## 阻断条件

任一阶段失败 → 停止并报告：

| 阶段 | 失败条件 | 行为 |
|---|---|---|
| Planner | 任务依赖未满足 | STOP，提示用户 |
| Dev | 改动超出范围 | STOP，询问用户 |
| Reviewer | `/review` BLOCKED | STOP，不继续 |
| QA | acceptance 不满足 | STOP，列出未完成项 |
| Git | `/security-scan` BLOCKED | STOP，不提交 |

## OVERRIDE

任一阶段可用 `OVERRIDE — <原因>` 跳过（**除了** Git Agent 的 `/security-scan`）。

## 使用示例

```
/auto-dev
```

Claude 会：
1. 自动选下一个任务
2. 执行完整流程
3. 在每个阶段报告进度
4. 遇到阻断时暂停

## 参数

```
/auto-dev --task TASK-3    # 指定任务
/auto-dev --dry-run        # 只走流程不实际执行
```

## Agent 角色定义

各 agent 的详细定义见 `.claude/agents/*.md`：
- `planner.md` — 任务拆解策略
- `dev.md` — 代码实现规范
- `reviewer.md` — 审查标准
- `qa.md` — 测试策略
- `git.md` — Git 操作约束
