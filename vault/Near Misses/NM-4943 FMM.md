---
near_miss: "NM-4943"
symbol: "FMM"
contract: "0xaAB2e7004c6E7b274702EbfE41f1C4C06391d044"
detected_at: "2026-12-26T01:01:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/71=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.788
max_drawdown_pct: 0.0
chg_30m_pct: 9.406
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.277
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4943 FMM

Coin: [[FMM-aab2d044]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/71=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.22 (need >=0.82)
- [[Rule F3]] PASS: liq $41,316 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/71=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.788%, max drawdown 0.0%, 30m change 9.406%, first touch TP, hypothetical exit TP 24.277% → WIN
