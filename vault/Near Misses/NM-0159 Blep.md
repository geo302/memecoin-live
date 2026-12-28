---
near_miss: "NM-0159"
symbol: "Blep"
contract: "0xF5bebA8f421A1202199d52782ab4016f788CE391"
detected_at: "2026-12-05T22:02:49-05:00"
failed_check: "F3"
failed_detail: "liq $19,907 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -10093
margin_diff_pct: -33.64
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 877.501
max_drawdown_pct: -16.294
chg_30m_pct: 810.487
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.951
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0159 Blep

Coin: [[Blep-f5bee391]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,907 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +64.05% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 6.60 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,907 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 254/113=2.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 877.501%, max drawdown -16.294%, 30m change 810.487%, first touch SL, hypothetical exit STOP -17.951% → LOSS
