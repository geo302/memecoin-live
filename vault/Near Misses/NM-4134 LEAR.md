---
near_miss: "NM-4134"
symbol: "LEAR"
contract: "0x4Bf4535785A36ac5f720FfDB6cbAbC22Be6D6E4E"
detected_at: "2026-12-24T02:03:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 51/47=1.09 (need >=2)"
margin_diff: -0.915
margin_diff_pct: -45.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.256
max_drawdown_pct: 0.0
chg_30m_pct: 55.895
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.043
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4134 LEAR

Coin: [[LEAR-4bf46e4e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 51/47=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +104% (need +50..+300), 1h +104% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $33,086 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 51/47=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.256%, max drawdown 0.0%, 30m change 55.895%, first touch TP, hypothetical exit TP 59.043% → WIN
