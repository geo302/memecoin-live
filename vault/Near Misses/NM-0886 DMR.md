---
near_miss: "NM-0886"
symbol: "DMR"
contract: "0x2865a29c2693591ab4420733532217268d39E934"
detected_at: "2026-12-15T18:39:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/73=1.19 (need >=2)"
margin_diff: -0.808
margin_diff_pct: -40.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.167
max_drawdown_pct: 0.0
chg_30m_pct: 19.167
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.807
hypothetical_outcome: "WIN"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0886 DMR

Coin: [[DMR-2865e934]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/73=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $35,433 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/73=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.167%, max drawdown 0.0%, 30m change 19.167%, first touch neither, hypothetical exit TIME_30M 16.807% → WIN
