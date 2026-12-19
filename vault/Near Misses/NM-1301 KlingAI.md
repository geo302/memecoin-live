---
near_miss: "NM-1301"
symbol: "KlingAI"
contract: "0xd309A31e5Df736B78BaF2BF24b4f29dfD8017bf6"
detected_at: "2026-12-17T03:37:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/77=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.38
max_drawdown_pct: 0.0
chg_30m_pct: 3.38
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.333
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1301 KlingAI

Coin: [[KlingAI-d3097bf6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/77=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $36,468 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/77=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.38%, max drawdown 0.0%, 30m change 3.38%, first touch neither, hypothetical exit F6_TIME 1.333% → WIN
