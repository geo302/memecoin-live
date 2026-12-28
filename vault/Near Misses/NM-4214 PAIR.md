---
near_miss: "NM-4214"
symbol: "PAIR"
contract: "0x15968d7B2663dd3e5E6086b7CCa8C3DA5763d595"
detected_at: "2026-12-24T06:15:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/69=1.09 (need >=2)"
margin_diff: -0.913
margin_diff_pct: -45.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.928
max_drawdown_pct: -7.548
chg_30m_pct: 1.928
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.09
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4214 PAIR

Coin: [[PAIR-1596d595]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/69=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $41,330 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/69=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.928%, max drawdown -7.548%, 30m change 1.928%, first touch neither, hypothetical exit F6_TIME -0.09% → LOSS
