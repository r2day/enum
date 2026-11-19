# enum

共享常量：订单、财务、商户、消息队列、Redis 键前缀（`prefix.go` 的 `LoginToken` 是键前缀，不是令牌）。当前 API 的 `go.mod` 没有直接引用本模块。

## 优化（2026-11-19）

问题和改造步骤见 [docs/optimization-2026-11-19.md](docs/optimization-2026-11-19.md)。总览在 [r2day/docs](https://github.com/r2day/docs/blob/main/architecture/2026-11-19-api-optimization.md)。
