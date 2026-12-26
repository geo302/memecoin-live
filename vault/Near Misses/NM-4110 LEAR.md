---
near_miss: "NM-4110"
symbol: "LEAR"
contract: "0x1962808C07169115f73FEb1566DBEbc19dA9De77"
detected_at: "2026-12-24T00:40:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/61=1.18 (need >=2)"
margin_diff: -0.82
margin_diff_pct: -41.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.747
max_drawdown_pct: 0.0
chg_30m_pct: 26.747
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.237
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4110 LEAR

Coin: [[LEAR-1962de77]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/61=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $37,128 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/61=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.747%, max drawdown 0.0%, 30m change 26.747%, first touch TP, hypothetical exit TP 24.237% → WIN
