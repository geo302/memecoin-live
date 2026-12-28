---
near_miss: "NM-1724"
symbol: "Candle"
contract: "0xFEA1d4dC751655aDd877A42A0795E326b6f9f912"
detected_at: "2026-12-18T07:06:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/60=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.482
max_drawdown_pct: -0.663
chg_30m_pct: 20.482
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.096
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1724 Candle

Coin: [[Candle-fea1f912]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/60=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $37,912 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/60=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.482%, max drawdown -0.663%, 30m change 20.482%, first touch neither, hypothetical exit TIME_30M 18.096% → WIN
