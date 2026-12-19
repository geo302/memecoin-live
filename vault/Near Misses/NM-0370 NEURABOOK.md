---
near_miss: "NM-0370"
symbol: "NEURABOOK"
contract: "0x13A8c4048356B59bFd2bd9A166e0b3b22c619b07"
detected_at: "2026-12-10T04:14:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.27 (need >=0.82)"
margin_diff: -0.547
margin_diff_pct: -66.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 63.188
max_drawdown_pct: -42.373
chg_30m_pct: 28.359
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -43.514
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0370 NEURABOOK

Coin: [[NEURABOOK-13a89b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.27 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.27 (need >=0.82)
- [[Rule F3]] PASS: liq $31,437 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 32/4=8.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 63.188%, max drawdown -42.373%, 30m change 28.359%, first touch SL, hypothetical exit STOP -43.514% → LOSS
