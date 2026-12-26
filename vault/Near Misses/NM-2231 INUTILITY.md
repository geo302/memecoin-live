---
near_miss: "NM-2231"
symbol: "INUTILITY"
contract: "0x78972B9D6E87132e936524ec8057D2d478d4d329"
detected_at: "2026-12-19T08:36:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/68=1.24 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.382
max_drawdown_pct: 0.0
chg_30m_pct: 13.158
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.879
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2231 INUTILITY

Coin: [[INUTILITY-7897d329]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/68=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $37,783 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/68=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 26.382%, max drawdown 0.0%, 30m change 13.158%, first touch TP, hypothetical exit TP 23.879% → WIN
