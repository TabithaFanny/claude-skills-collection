# 文件头模板

新建代码文件时，在文件顶部添加说明注释。

## 为什么需要文件头

1. **帮助 AI 理解上下文** — AI 读文件时先看到概述，减少误解
2. **帮助人类快速定位** — 不用读完整个文件就知道它干什么
3. **强制思考设计** — 写文件头时会思考这个文件的职责边界

## 模板（按语言）

### TypeScript / JavaScript

```typescript
/**
 * @file [文件功能简述]
 * @description
 *   [详细描述，2-3 句话]
 *
 * @example
 *   [简单使用示例]
 *
 * @dependencies
 *   - [依赖1]
 *   - [依赖2]
 */
```

### Python

```python
"""
[文件功能简述]

Description:
    [详细描述，2-3 句话]

Example:
    [简单使用示例]

Dependencies:
    - [依赖1]
    - [依赖2]
"""
```

### Go

```go
// Package [包名] [功能简述]
//
// [详细描述，2-3 句话]
//
// Example:
//
//	[简单使用示例]
```

### Shell

```bash
#!/bin/bash
# ============================================================
# [脚本功能简述]
#
# Description:
#   [详细描述]
#
# Usage:
#   ./script.sh [参数说明]
#
# Dependencies:
#   - [依赖1]
# ============================================================
```

## 简化版（小文件可用）

```typescript
// [文件名]: [一句话说明做什么]
```

## 什么时候不需要

- 测试文件（文件名已说明）
- 配置文件（JSON/YAML 等）
- 自动生成的文件
- 单个导出的 index 文件

## 示例

### 好的文件头

```typescript
/**
 * @file UserService - 用户业务逻辑层
 * @description
 *   处理用户相关的业务逻辑，包括注册、登录、信息更新。
 *   不直接操作数据库，通过 UserRepository 访问数据。
 *
 * @example
 *   const userService = new UserService(userRepo);
 *   const user = await userService.register({ email, password });
 *
 * @dependencies
 *   - UserRepository
 *   - PasswordHasher
 *   - EmailValidator
 */
```

### 差的文件头

```typescript
/**
 * @file UserService.ts
 * @author John
 * @date 2024-01-01
 * @version 1.0.0
 * @copyright Company Inc.
 */
// ↑ 这些信息没有实际价值，git 都能查到
```

## 原则

1. **写有用的信息** — 不要写 git 能查到的（作者、日期、版本）
2. **保持简洁** — 3-5 行足够，不要写成文档
3. **及时更新** — 文件职责变了要更新文件头
4. **不要过度** — 小工具函数不需要长篇大论
