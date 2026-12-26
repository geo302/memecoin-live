---
near_miss: "NM-4692"
symbol: "ANTSCI"
contract: "0x95a9E655A2Cd00a17f7e4183273187186f483C5B"
detected_at: "2026-12-25T10:18:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 113/68=1.66 (need >=2)"
margin_diff: -0.338
margin_diff_pct: -16.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.744
max_drawdown_pct: -5.964
chg_30m_pct: 22.114
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.089
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4692 ANTSCI

Coin: [[ANTSCI-95a93c5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 113/68=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +55.12% (need +50..+300), 1h +294% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $46,964 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 113/68=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.744%, max drawdown -5.964%, 30m change 22.114%, first touch TP, hypothetical exit BREAKEVEN 0.089% → WIN
