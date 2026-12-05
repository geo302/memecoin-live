---
near_miss: "NM-0124"
symbol: "KEYINU"
contract: "0x320F931874631C2582C24852Ce4F3fe09cAE3481"
detected_at: "2026-12-04T03:24:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 229/162=1.41 (need >=2)"
margin_diff: -0.586
margin_diff_pct: -29.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 78.058
max_drawdown_pct: 0.0
chg_30m_pct: 43.204
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.518
hypothetical_outcome: "WIN"
smart_wallet_count: 74
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0124 KEYINU

Coin: [[KEYINU-320f3481]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 229/162=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +66.48% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 3.54 (need >=0.82)
- [[Rule F3]] PASS: liq $39,026 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 229/162=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 78.058%, max drawdown 0.0%, 30m change 43.204%, first touch TP, hypothetical exit TP 31.518% → WIN
