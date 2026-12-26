---
near_miss: "NM-4092"
symbol: "LEAR"
contract: "0x690eEa0C8FbBc7c2FEF8e11E1171eC9f36Bf855e"
detected_at: "2026-12-23T23:43:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/61=1.28 (need >=2)"
margin_diff: -0.721
margin_diff_pct: -36.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.961
max_drawdown_pct: 0.0
chg_30m_pct: 21.961
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.546
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4092 LEAR

Coin: [[LEAR-690e855e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/61=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $42,941 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/61=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.961%, max drawdown 0.0%, 30m change 21.961%, first touch TP, hypothetical exit TP 19.546% → WIN
