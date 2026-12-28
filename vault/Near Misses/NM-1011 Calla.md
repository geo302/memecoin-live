---
near_miss: "NM-1011"
symbol: "Calla"
contract: "0xAdDf5596d41ea346F5CC2989D4F2A59FDF333f8E"
detected_at: "2026-12-16T04:14:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/74=1.19 (need >=2)"
margin_diff: -0.811
margin_diff_pct: -40.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.495
max_drawdown_pct: 0.0
chg_30m_pct: 16.495
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.188
hypothetical_outcome: "WIN"
smart_wallet_count: 2
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1011 Calla

Coin: [[Calla-addf3f8e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/74=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,977 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/74=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.495%, max drawdown 0.0%, 30m change 16.495%, first touch neither, hypothetical exit TIME_30M 14.188% → WIN
