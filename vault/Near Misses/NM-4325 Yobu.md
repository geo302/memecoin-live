---
near_miss: "NM-4325"
symbol: "Yobu"
contract: "0x01566D99216e21A227a564c1D59a1bcb4c1A60cD"
detected_at: "2026-12-24T12:50:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/92=1.04 (need >=2)"
margin_diff: -0.957
margin_diff_pct: -47.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.072
max_drawdown_pct: 0.0
chg_30m_pct: 13.072
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.833
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4325 Yobu

Coin: [[Yobu-015660cd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/92=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.38 (need >=0.82)
- [[Rule F3]] PASS: liq $41,737 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/92=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.072%, max drawdown 0.0%, 30m change 13.072%, first touch neither, hypothetical exit TIME_30M 10.833% → WIN
