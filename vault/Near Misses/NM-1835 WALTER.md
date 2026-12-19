---
near_miss: "NM-1835"
symbol: "WALTER"
contract: "0x1330EBa76dC8B8DF1ed610D40875ebc4E311ee55"
detected_at: "2026-12-18T13:23:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/60=1.55 (need >=2)"
margin_diff: -0.45
margin_diff_pct: -22.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.464
max_drawdown_pct: 0.0
chg_30m_pct: 12.464
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.237
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1835 WALTER

Coin: [[WALTER-1330ee55]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/60=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +89.12% (need +50..+300), 1h +564% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.65 (need >=0.82)
- [[Rule F3]] PASS: liq $25,165 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/60=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 12.464%, max drawdown 0.0%, 30m change 12.464%, first touch neither, hypothetical exit TIME_30M 10.237% → WIN
