# 2026-11-19 扫描：问题与优化步骤

只读扫描本仓库。总览见 [r2day/docs](https://github.com/r2day/docs/blob/main/architecture/2026-11-19-api-optimization.md)。

共享常量包。文件有 `order.go`、`finance.go`、`merchant.go`、`mq.go`、`prefix.go`、`errors.go`、`es.go`。当前 18 个 API 的 `go.mod` 没有直接 require 本模块。`prefix.go` 里的 `LoginToken` 是 Redis 键前缀 `login_token`，不是令牌值。

本次没有发现密钥或可利用缺陷。

## 问题

### P2 IDE 工程文件已跟踪

`.idea/enum.iml`、`.idea/modules.xml`、`.idea/workspace.xml` 已入库。`workspace.xml` 里没有口令字段，但 IDE 状态不应进仓库。

### P2 README 与目录不一致

README 只写了订单状态和通知类型。目录里还有财务、商户、消息队列和 Redis 前缀。

## 步骤

1. `git rm -r --cached .idea`，把 `.idea/` 写入 `.gitignore`。
2. README 改成目录里实际有的常量分组。订单状态若与 `f9z/order` 重复，调用方只保留一处，避免两套数字。
