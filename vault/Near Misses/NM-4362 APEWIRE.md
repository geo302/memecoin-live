---
near_miss: "NM-4362"
symbol: "APEWIRE"
contract: "0xAc4E5c216B73b0416F5540394638f9d6fD6062C7"
detected_at: "2026-12-24T15:00:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/85=1.21 (need >=2)"
margin_diff: -0.788
margin_diff_pct: -39.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.648
max_drawdown_pct: 0.0
chg_30m_pct: 14.648
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.378
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4362 APEWIRE

Coin: [[APEWIRE-ac4e62c7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/85=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +297% (need +50..+300), 1h +297% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $46,019 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/85=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.648%, max drawdown 0.0%, 30m change 14.648%, first touch neither, hypothetical exit TIME_30M 12.378% → WIN
