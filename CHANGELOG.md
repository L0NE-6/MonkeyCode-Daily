# Changelog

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
