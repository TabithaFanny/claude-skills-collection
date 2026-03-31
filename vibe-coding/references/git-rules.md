# Git 操作规范

## 安全原则

1. **不破坏历史** — 已推送的提交不要改
2. **不强制推送** — 除非你 100% 知道在做什么
3. **先拉后推** — 每次推送前先 `git pull`
4. **分支开发** — 不要直接在 main 上改

## 禁止操作

| 命令 | 风险 | 替代方案 |
|------|------|----------|
| `git push --force` | 覆盖远程历史 | `git push`，冲突用 merge |
| `git reset --hard HEAD~n` | 丢弃修改 | `git revert` 逐个回滚 |
| `git commit --amend`（已推送） | 改写公开历史 | 新建提交补充 |
| `git rebase`（公共分支） | 历史混乱 | `git merge` |
| `git branch -D main` | 删除主分支 | 禁止 |

## 提交规范

### 提交信息格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type 类型

- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档更新
- `style`: 格式调整（不影响代码逻辑）
- `refactor`: 重构（不是新功能也不是修 bug）
- `test`: 测试相关
- `chore`: 构建/工具/依赖更新

### 示例

```
feat(auth): add JWT token refresh

- Add refresh token endpoint
- Update token expiry to 7 days
- Add token rotation on refresh

Closes #123
```

## 分支策略

```
main (生产)
  │
  ├── develop (开发)
  │     │
  │     ├── feature/user-auth
  │     ├── feature/payment
  │     └── fix/login-bug
  │
  └── hotfix/critical-fix (紧急修复)
```

### 命名规范

- 功能分支：`feature/[功能名]`
- 修复分支：`fix/[问题描述]`
- 热修复：`hotfix/[问题描述]`

## 工作流程

### 开始新功能

```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-feature
```

### 提交改动

```bash
git add [具体文件]  # 不要用 git add .
git commit -m "feat(scope): description"
```

### 推送前检查

```bash
git pull origin develop  # 先拉取最新
git push origin feature/my-feature
```

### 合并到 develop

```bash
# 通过 PR/MR，不要直接 merge
```

## 紧急回滚

如果刚推送的代码有问题：

```bash
# 方法1：revert（推荐）
git revert HEAD
git push

# 方法2：如果还没人拉取，可以 reset + force push（谨慎）
git reset --hard HEAD~1
git push --force  # 确认没人在用这个分支
```

## .gitignore 必须包含

```gitignore
# 环境变量
.env
.env.local
.env.*.local

# 依赖
node_modules/
vendor/
venv/

# 构建产物
dist/
build/
*.pyc

# IDE
.idea/
.vscode/
*.swp

# 系统文件
.DS_Store
Thumbs.db

# 日志
*.log
logs/

# 敏感信息
*.pem
*.key
credentials.json
```

## AI 操作 Git 的原则

1. **不要自动 push** — 除非用户明确要求
2. **不要 force push** — 永远不要
3. **提交前确认** — 列出要提交的文件让用户确认
4. **小步提交** — 一个功能一个提交，不要攒一堆
5. **有意义的信息** — 不要写「update」「fix」这种无意义的提交信息
