---
near_miss: "NM-2266"
symbol: "Banthropic"
contract: "0x58330b1620cA230c022a6E118f16d9e35602aA68"
detected_at: "2026-12-19T10:04:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/73=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -26.321
chg_30m_pct: -26.321
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -27.78
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2266 Banthropic

Coin: [[Banthropic-5833aa68]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/73=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +259% (need +50..+300), 1h +259% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $44,427 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/73=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -26.321%, 30m change -26.321%, first touch SL, hypothetical exit STOP -27.78% → LOSS
