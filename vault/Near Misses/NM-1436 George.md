---
near_miss: "NM-1436"
symbol: "George"
contract: "0xBB17545173fea20D79E21180A446159D150AC936"
detected_at: "2026-12-17T11:50:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/80=1.02 (need >=2)"
margin_diff: -0.975
margin_diff_pct: -48.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.765
max_drawdown_pct: -1.452
chg_30m_pct: 7.765
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.631
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1436 George

Coin: [[George-bb17c936]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/80=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $37,478 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/80=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.765%, max drawdown -1.452%, 30m change 7.765%, first touch neither, hypothetical exit F6_TIME 5.631% → WIN
