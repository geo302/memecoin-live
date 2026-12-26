---
near_miss: "NM-1297"
symbol: "MEGA"
contract: "0x124A93e5455398675030fE90F9446aFcF0A82Ac1"
detected_at: "2026-12-17T03:14:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/65=1.09 (need >=2)"
margin_diff: -0.908
margin_diff_pct: -45.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.817
max_drawdown_pct: 0.0
chg_30m_pct: 23.817
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.365
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1297 MEGA

Coin: [[MEGA-124a2ac1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/65=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $33,281 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/65=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 23.817%, max drawdown 0.0%, 30m change 23.817%, first touch TP, hypothetical exit TP 21.365% → WIN
