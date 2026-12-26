---
near_miss: "NM-3134"
symbol: "Dream"
contract: "0xC2a5ae2045Fb7C49799de7cAd6CDEaFb76Ac39a1"
detected_at: "2026-12-21T11:44:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 151/132=1.14 (need >=2)"
margin_diff: -0.856
margin_diff_pct: -42.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.297
max_drawdown_pct: 0.0
chg_30m_pct: 10.297
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.113
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3134 Dream

Coin: [[Dream-c2a539a1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 151/132=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +251% (need +50..+300), 1h +251% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $41,690 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 151/132=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.297%, max drawdown 0.0%, 30m change 10.297%, first touch neither, hypothetical exit F6_TIME 8.113% → WIN
