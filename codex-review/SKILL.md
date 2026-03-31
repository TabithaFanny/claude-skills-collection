---
name: codex-review
description: |
  当用户说"codex审查"、"codex review"、"让codex审一下"、"用codex审查代码"时使用。
  这个skill调用OpenAI Codex来进行代码审查。
---

# Codex 代码审查 Skill

## 触发词（任一即激活）

- "codex审查"
- "codex review"
- "让codex审一下"
- "用codex审查"
- "codex帮忙看看"
- "codex帮忙review"

## 执行步骤

当用户请求 Codex 审查时，按以下顺序执行：

### 1. 启动 Codex 审查

```
!codex review --background
```

### 2. 等待并检查状态

```
!codex status
```

如果还在运行，等待几秒后再次检查。

### 3. 获取结果

```
!codex result
```

### 4. 呈现审查结果

将 Codex 的审查结果整理后呈现给用户，包括：
- 发现的问题
- 建议改进的地方
- 总体评价

## 注意事项

- Codex 使用 `~/.codex/config.toml` 中的配置
- 当前配置使用 `gpt-5.3-codex` 模型
- 长时间任务建议加 `--background` 参数

## 快速命令

```bash
!codex review --background && !codex status && !codex result
```
