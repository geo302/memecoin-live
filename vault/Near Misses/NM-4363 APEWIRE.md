---
near_miss: "NM-4363"
symbol: "APEWIRE"
contract: "0xc7dF890D36492e592FeF5D3E1E4631552D2dcd6c"
detected_at: "2026-12-24T15:03:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/55=1.35 (need >=2)"
margin_diff: -0.655
margin_diff_pct: -32.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.142
max_drawdown_pct: 0.0
chg_30m_pct: 31.142
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.545
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4363 APEWIRE

Coin: [[APEWIRE-c7dfcd6c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/55=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $39,967 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/55=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.142%, max drawdown 0.0%, 30m change 31.142%, first touch TP, hypothetical exit TP 28.545% → WIN
