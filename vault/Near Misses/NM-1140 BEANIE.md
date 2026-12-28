---
near_miss: "NM-1140"
symbol: "BEANIE"
contract: "0xF0E1Ed01d17D569478B730E22691F8759272e11f"
detected_at: "2026-12-16T15:10:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/65=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.559
max_drawdown_pct: 0.0
chg_30m_pct: 20.559
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.172
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1140 BEANIE

Coin: [[BEANIE-f0e1e11f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/65=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $32,792 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/65=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.559%, max drawdown 0.0%, 30m change 20.559%, first touch neither, hypothetical exit TIME_30M 18.172% → WIN
