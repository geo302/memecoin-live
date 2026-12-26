---
near_miss: "NM-2232"
symbol: "INUTILITY"
contract: "0x0b77604deeDaabd110d4eC4671c902368Ec205B6"
detected_at: "2026-12-19T08:40:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/73=1.07 (need >=2)"
margin_diff: -0.932
margin_diff_pct: -46.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.616
max_drawdown_pct: 0.0
chg_30m_pct: 8.616
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.465
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2232 INUTILITY

Coin: [[INUTILITY-0b7705b6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/73=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $37,917 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/73=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 8.616%, max drawdown 0.0%, 30m change 8.616%, first touch neither, hypothetical exit F6_TIME 6.465% → WIN
