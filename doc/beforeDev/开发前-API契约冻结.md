# EasyTrip API 契约冻结（V1）

## 1. 约束
- 鉴权：JWT + HttpOnly Cookie。
- 返回结构统一：`{ code, message, requestId, data }`。
- 分页参数统一：`page`（从1开始）、`pageSize`（默认20，最大50）。
- 时间字段统一 ISO8601（UTC）。

## 2. 认证接口

### POST /api/auth/register
- body: `email`, `password`
- 成功：返回用户基础信息

### POST /api/auth/login
- body: `email`, `password`
- 成功：设置 HttpOnly Cookie

### POST /api/auth/logout
- 成功：清理会话

### POST /api/auth/forgot-password
- body: `email`
- 成功：返回统一提示（防枚举）

### POST /api/auth/reset-password
- body: `email`, `verifyCode`, `newPassword`

### GET /api/auth/me
- 返回当前登录用户信息

## 3. 内容接口

### GET /api/articles
- query: `topic`, `city`, `tag`, `q`, `page`, `pageSize`, `sortBy`
- `sortBy`：`publishedAtDesc`（默认）/`updatedAtSourceDesc`

### GET /api/articles/:slug
- 返回字段必须包含：`source_url`, `updated_at_source`, `disclaimer_type`

### GET /api/topics/:topic/articles （可选）
- 语义化路由别名，可映射到 `/api/articles?topic=...`

## 4. 收藏接口

### GET /api/favorites
- 仅登录可访问

### POST /api/favorites
- body: `articleId`
- 幂等成功（重复收藏返回成功，不报错）

### DELETE /api/favorites/:articleId
- 幂等成功（不存在也返回成功）

## 5. 外链与统计

### GET /go/:token
- 记录点击事件后 302 跳转至外链
- token 需签名校验且有有效期

### POST /api/tracking/click
- 兼容预留（默认走 `/go/:token` 即可）

### GET /api/admin/analytics/clicks
- 支持按 `dateRange/topic/city/sourcePage` 聚合查询

## 6. 错误码冻结
- `AUTH_INVALID_CREDENTIALS`
- `AUTH_UNAUTHORIZED`
- `VALIDATION_FAILED`
- `RESOURCE_NOT_FOUND`
- `RATE_LIMITED`
- `INTERNAL_ERROR`

## 7. 联调约定
- 前端仅通过 `/go/[token]` 发起外链跳转。
- 详情页缺少 `source_url` 时，外链按钮隐藏。
- `disclaimer_type=medical` 时，前端强制展示医疗免责声明。
