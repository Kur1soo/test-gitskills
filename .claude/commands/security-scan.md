---
description: 安全扫描 — 密钥、凭证、依赖漏洞。阻断性，无 OVERRIDE。
---

# /security-scan — 安全扫描

此扫描无 OVERRIDE。

## 1. 确定范围

默认扫描暂存 diff + 未跟踪文件：
```bash
git diff --staged && git ls-files --others --exclude-standard
```

用户传 `--full` -> 扫全量工作区（`git ls-files`）。

## 2. 密钥正则扫描

```
AWS Access Key:      AKIA[0-9A-Z]{16}
AWS Secret:          (?i)aws(.{0,20})?(secret|access)?(.{0,20})?['"][A-Za-z0-9/+=]{40}['"]
GitHub PAT:          ghp_[A-Za-z0-9]{36}
GitHub OAuth:        gho_[A-Za-z0-9]{36}
GitHub Fine-grained: github_pat_[A-Za-z0-9_]{82}
OpenAI:              sk-[A-Za-z0-9]{20,}
Anthropic:           sk-ant-[A-Za-z0-9-_]{90,}
Slack Token:         xox[baprs]-[A-Za-z0-9-]{10,}
Stripe Live:         sk_live_[A-Za-z0-9]{24,}
Google API:          AIza[0-9A-Za-z_-]{35}
Private Key:         -----BEGIN (RSA |EC |OPENSSH |DSA )?PRIVATE KEY-----
JWT:                 eyJ[A-Za-z0-9_-]{10,}\.eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}
通用:                (?i)(api[_-]?key|api[_-]?token|secret|password|passwd|pwd|auth[_-]?token)\s*[=:]\s*['"][^'"\s]{8,}['"]
```

匹配到 -> 报告 file:line + 脱敏片段（只显示前 4 字符）。

## 3. 敏感文件名检查

以下文件禁止提交：

```
.env
.env.*           （.env.example / .env.template 除外）
*.pem, *.key, *.pfx
id_rsa, id_dsa
credentials.json, service-account*.json
secrets.yaml, secrets.yml, *.kdbx
.aws/credentials
.npmrc           （含 _authToken 时）
```

有暂存 -> BLOCKED。

## 4. 高熵字符串（启发式）

源文件中（排除测试/fixtures/文档）：
- 字符串 >= 32 字符 + Shannon 熵 > 4.5 -> 标记警告（不自动阻断）

## 5. 依赖审计

| 栈 | 命令 |
|---|---|
| Node | `npm audit --audit-level=high --omit=dev` |
| Python | `pip-audit` 或 `safety check` |
| Rust | `cargo audit` |
| Go | `govulncheck ./...` |

工具未安装 -> 警告（不阻断）。发现 critical/high -> BLOCKED。

## 6. 输出结论

```
=== /security-scan ===
[过] 密钥正则: clean            (或: [拒] 密钥正则: 2 findings)
[过] 敏感文件: 无               (或: [拒] 敏感文件: .env 已暂存)
[警] 熵检查: src/config.ts:42 可疑字符串
[过] 依赖: 0 high/critical      (或: [拒] 依赖: lodash@4.17.20 1 critical CVE)

Verdict: PASS    (或: BLOCKED)
```

## 7. BLOCKED 后

每项发现：
1. 显示 file:line
2. 显示脱敏匹配
3. 修复建议：
   - 密钥在代码中 -> 移到环境变量 + 轮换已泄漏密钥
   - 敏感文件暂存 -> `git rm --cached <file>` + 加 `.gitignore`
   - 漏洞 -> 升级到修复版本

不继续 commit/push。

## 禁止

- 允许用户"忽略"密钥发现
- 用 OVERRIDE 跳过（此扫描无 override）
- 自动脱敏后继续提交
- 把 `.env.example` 当 `.env` 处理
