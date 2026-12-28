---
near_miss: "NM-3765"
symbol: "BLOOD"
contract: "0xfc99431d58330ff85Fbe78939528b5A3Cf6020e9"
detected_at: "2026-12-23T02:53:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/64=1.28 (need >=2)"
margin_diff: -0.719
margin_diff_pct: -35.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.043
max_drawdown_pct: 0.0
chg_30m_pct: 29.043
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.488
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3765 BLOOD

Coin: [[BLOOD-fc9920e9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/64=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $40,496 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/64=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.043%, max drawdown 0.0%, 30m change 29.043%, first touch TP, hypothetical exit TP 26.488% → WIN
