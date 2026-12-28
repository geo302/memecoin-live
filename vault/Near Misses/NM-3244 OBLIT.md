---
near_miss: "NM-3244"
symbol: "OBLIT"
contract: "0x0C48681C267FBc4e5C411c8055F2Ef849dEAD2b9"
detected_at: "2026-12-21T18:55:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/51=1.08 (need >=2)"
margin_diff: -0.922
margin_diff_pct: -46.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.218
max_drawdown_pct: 0.0
chg_30m_pct: 45.218
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.342
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3244 OBLIT

Coin: [[OBLIT-0c48d2b9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/51=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,679 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/51=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.218%, max drawdown 0.0%, 30m change 45.218%, first touch TP, hypothetical exit TP 42.342% → WIN
