# Changelog

## v1.2.0 - 2026-12-29

- Cap 求解上限对齐厂商 `captcha.go`：`c` 1–100、`s` 1–128、`d` 1–5、token ≤ 512；超出上限才报协议错误。
- 钱包 `balance` 按千分之一积分换算（`/1000`）后写入报告与余额增量，和网页控制台口径一致。
- 兑换码回读的余额增量改用紧凑数字格式，避免小数被四舍五入成 0。
- 新增离线测试：厂商上限 `s=128 / d=5`、越界拒绝、千分之一积分换算。

## v1.1.0 - 2026-12-18

- 签到成功后补充任务中心项（best-effort）：`GET /api/v1/users/invitations` 邀请概览、`GET /api/v1/users/wallet` 钱包余额。
- 新增 `MONKEYCODE_EXCHANGE_CODES` 环境变量：逐个 `POST /api/v1/users/wallet/exchange` 兑换积分并回读钱包增量。
- 补充项失败只附注，不影响签到结论；新增离线测试。

## v1.0.0 - 2026-11-24

- Added multi-account support for MonkeyCode China and International.
- Added strict server readback: a successful HTTP response alone is not treated as a completed check-in.
- Added the Cap challenge, local proof-of-work solver, redeem, submit, and status-confirmation flow.
- Added GitHub Actions daily execution and offline tests.
- Added six-language documentation and payment QR assets.
