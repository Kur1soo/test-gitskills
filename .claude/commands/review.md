---
description: 质量检查 — lint、类型、测试、复杂度、代码异味。任一失败即阻断。
---

# /review — 质量检查

结论只有 `PASS` 或 `BLOCKED`。BLOCKED 时 `/git:cp` 不会推送。

## 1. 检测工具链

| 文件 | 栈 | Lint | 类型检查 | 测试 |
|---|---|---|---|---|
| `package.json` | Node/TS | `npm run lint`（或 `eslint .`） | `tsc --noEmit` | `npm test` |
| `pyproject.toml`/`requirements.txt` | Python | `ruff check .` | `mypy .` | `pytest -q` |
| `Cargo.toml` | Rust | `cargo clippy -- -D warnings` | `cargo check` | `cargo test` |
| `go.mod` | Go | `go vet ./...` | `go build ./...` | `go test ./...` |
| `pubspec.yaml` | Flutter/Dart | `flutter analyze` | （内置） | `flutter test` |

多种匹配 -> 全部执行。无法检测 -> 问用户。

## 2. 确定范围

默认对比 `main`：
```bash
git diff main...HEAD --name-only && git diff main...HEAD --stat
```

只需看暂存区时：`git diff --staged --name-only`

## 3. 执行检查（全部跑完，不因前置失败跳过）

### Lint
运行 lint 命令，捕获 stdout + stderr + exit code。

### 类型
运行类型检查，捕获 exit code。

### 测试
运行测试套件，记录通过/失败数。

### 复杂度/异味（Claude 审查 diff）
标记：
- 函数 > 50 行
- 圈复杂度 > 15
- 文件 > 500 行
- 模糊命名：`tmp`、`data2`、`helper`、`manager`、`util` 无限定词
- Hack 模式：`@ts-ignore`、`# type: ignore`、`eval(`、`// HACK`、`// FIXME`
- 注释掉的代码块
- 魔法数字无常量
- 嵌套 > 3 层

### Diff 规模
```bash
git diff main...HEAD --shortstat
```
> 400 行 -> 标记警告（不自动阻断，但需说明理由）

## 4. 输出结论

```
=== /review ===
[过] Lint: clean                     (或: [拒] Lint: 3 errors)
[过] Types: clean                    (或: [拒] Types: 2 errors)
[过] Tests: 47 passed                (或: [拒] Tests: 2 failed, 45 passed)
[过] Complexity: ok                  (或: [警] Complexity: handleRequest = 18 [阈值 15])
[过] Diff size: 124 lines            (或: [警] Diff size: 612 lines [阈值 400])

Verdict: PASS    (或: BLOCKED)
```

BLOCKED 时列出每项失败的 file:line + 修复建议。

## 5. BLOCKED 后

- 不提供"跳过"选项
- 可尝试修复（用户同意的话）或报告后停止
- 不调用 `/git:cm` 或 `/git:cp`，直到变为 PASS

注意：测试需要运行中的数据库等环境时 -> 报告"测试跳过 — 环境不可用"，标记 [警]（警告，不阻断）。已有的测试失败仍为 BLOCKED，但标注为预存问题。
