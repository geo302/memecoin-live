---
near_miss: "NM-2261"
symbol: "Banthropic"
contract: "0xfd8243Ab65559A2A0b25F029AA1EffedAce58364"
detected_at: "2026-12-19T09:53:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/60=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.892
max_drawdown_pct: 0.0
chg_30m_pct: 21.892
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.478
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2261 Banthropic

Coin: [[Banthropic-fd828364]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/60=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,791 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/60=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.892%, max drawdown 0.0%, 30m change 21.892%, first touch TP, hypothetical exit TP 19.478% → WIN
