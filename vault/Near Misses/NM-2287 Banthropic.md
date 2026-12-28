---
near_miss: "NM-2287"
symbol: "Banthropic"
contract: "0xeF481975ae53f9529B15356FfA15985B61f6Ea7b"
detected_at: "2026-12-19T11:00:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/77=1.26 (need >=2)"
margin_diff: -0.74
margin_diff_pct: -37.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.747
max_drawdown_pct: 0.0
chg_30m_pct: 0.053
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.929
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2287 Banthropic

Coin: [[Banthropic-ef48ea7b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/77=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $42,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/77=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.747%, max drawdown 0.0%, 30m change 0.053%, first touch neither, hypothetical exit F6_TIME -1.929% → LOSS
