---
near_miss: "NM-1828"
symbol: "WALTER"
contract: "0x4364eE73AC12b310521081Cc9113f42375f63359"
detected_at: "2026-12-18T13:06:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/62=1.21 (need >=2)"
margin_diff: -0.79
margin_diff_pct: -39.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.382
max_drawdown_pct: 0.0
chg_30m_pct: 6.384
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 4.278
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1828 WALTER

Coin: [[WALTER-43643359]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/62=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,641 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/62=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.382%, max drawdown 0.0%, 30m change 6.384%, first touch neither, hypothetical exit TIME_30M 4.278% → WIN
