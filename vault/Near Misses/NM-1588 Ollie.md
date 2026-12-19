---
near_miss: "NM-1588"
symbol: "Ollie"
contract: "0xE39A8Ae6822D17a41f01651111B9464637BE176f"
detected_at: "2026-12-17T20:32:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/64=1.27 (need >=2)"
margin_diff: -0.734
margin_diff_pct: -36.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.817
max_drawdown_pct: 0.0
chg_30m_pct: 18.817
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.465
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1588 Ollie

Coin: [[Ollie-e39a176f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/64=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +257% (need +50..+300), 1h +257% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $41,226 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/64=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.817%, max drawdown 0.0%, 30m change 18.817%, first touch neither, hypothetical exit TIME_30M 16.465% → WIN
