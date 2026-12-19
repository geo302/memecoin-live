---
near_miss: "NM-1009"
symbol: "Calla"
contract: "0x714fc45162052a0C873239a50814C927989A0Fce"
detected_at: "2026-12-16T04:06:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/78=1.09 (need >=2)"
margin_diff: -0.91
margin_diff_pct: -45.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.575
max_drawdown_pct: 0.0
chg_30m_pct: 6.073
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 3.972
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1009 Calla

Coin: [[Calla-714f0fce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/78=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $35,062 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/78=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.575%, max drawdown 0.0%, 30m change 6.073%, first touch neither, hypothetical exit TIME_30M 3.972% → WIN
