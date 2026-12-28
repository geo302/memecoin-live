---
near_miss: "NM-4144"
symbol: "LEAR"
contract: "0x90f587718D55CE2C78381696c620d39B7F9684de"
detected_at: "2026-12-24T02:37:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/55=1.29 (need >=2)"
margin_diff: -0.709
margin_diff_pct: -35.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.38
max_drawdown_pct: 0.0
chg_30m_pct: 10.38
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.194
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4144 LEAR

Coin: [[LEAR-90f584de]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/55=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $40,574 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/55=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.38%, max drawdown 0.0%, 30m change 10.38%, first touch neither, hypothetical exit F6_TIME 8.194% → WIN
