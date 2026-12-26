---
near_miss: "NM-4298"
symbol: "TYPTO"
contract: "0xb200000000000000000000775E3FcC106549a610"
detected_at: "2026-12-24T10:54:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 462/267=1.73 (need >=2)"
margin_diff: -0.27
margin_diff_pct: -13.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.415
max_drawdown_pct: -8.266
chg_30m_pct: -4.455
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.167
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4298 TYPTO

Coin: [[TYPTO-b200a610]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 462/267=1.73 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.05% (need +50..+300), 1h +2130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.12 (need >=0.82)
- [[Rule F3]] PASS: liq $134,473 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 462/267=1.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 22.415%, max drawdown -8.266%, 30m change -4.455%, first touch TP, hypothetical exit F6_TIME 2.167% → WIN
