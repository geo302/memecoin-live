---
near_miss: "NM-1718"
symbol: "RoboClaw"
contract: "0x285Ddcc366F5938e1962A986B0123faFD590CE6e"
detected_at: "2026-12-18T06:39:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/42=1.93 (need >=2)"
margin_diff: -0.071
margin_diff_pct: -3.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 457.48
max_drawdown_pct: 0.0
chg_30m_pct: 451.467
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.0
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1718 RoboClaw

Coin: [[RoboClaw-285dce6e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/42=1.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.61% (need +50..+300), 1h +621% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $25,210 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/42=1.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 457.48%, max drawdown 0.0%, 30m change 451.467%, first touch TP, hypothetical exit TP 19.0% → WIN
