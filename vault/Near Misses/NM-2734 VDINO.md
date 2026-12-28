---
near_miss: "NM-2734"
symbol: "VDINO"
contract: "0xF7cADb21196F46c7F8Fa9f91E7F55041550d373D"
detected_at: "2026-12-20T10:46:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/57=1.75 (need >=2)"
margin_diff: -0.246
margin_diff_pct: -12.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 364.437
max_drawdown_pct: 0.0
chg_30m_pct: 232.662
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.084
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2734 VDINO

Coin: [[VDINO-f7ca373d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/57=1.75 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +547% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.57 (need >=0.82)
- [[Rule F3]] PASS: liq $31,485 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/57=1.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 364.437%, max drawdown 0.0%, 30m change 232.662%, first touch TP, hypothetical exit TP 34.084% → WIN
