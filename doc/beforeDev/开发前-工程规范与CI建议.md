# EasyTrip 工程规范与 CI 建议（V1 最小版）

## 1. 分支策略（T12）
- 主分支：`main`（始终可发布）
- 开发分支：`feature/<scope>-<short-desc>`
- 修复分支：`fix/<scope>-<short-desc>`
- 禁止直接推送 `main`，必须走 PR。

## 2. PR 规范（T12）
- PR 模板必须包含：背景、改动点、测试说明、风险与回滚方案。
- 至少 1 名 reviewer 通过后才能合并。
- 变更涉及接口时必须附接口变更说明。

## 3. 环境配置模板（T13）
- 提供 `.env.example`，最小变量：
  - `NODE_ENV`
  - `DATABASE_URL`
  - `JWT_SECRET`
  - `REDIRECT_TOKEN_SECRET`
  - `APP_BASE_URL`
- 禁止将真实密钥提交仓库。

## 4. CI 最小流水线（T14）
- PR 触发任务：
  1. `lint`
  2. `build`
  3. `test`（单元测试）
- 任一失败阻止合并。
- 主分支增加 nightly 构建（可选）。

## 5. 日志与健康检查（T15）
- 日志字段统一：`timestamp`, `level`, `requestId`, `route`, `userId?`, `durationMs`, `statusCode`。
- 健康检查接口：
  - `GET /healthz`（进程存活）
  - `GET /readyz`（依赖可用，如 DB）
- 错误日志分级：`warn/error/fatal`，禁止输出敏感信息。

## 6. 完成标准
- 团队按统一分支与 PR 模板协作。
- CI 在 PR 自动执行并形成门禁。
- 关键服务具备 requestId 可追踪与健康检查。
