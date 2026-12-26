---
near_miss: "NM-2172"
symbol: "WHOSRIGHT"
contract: "0xB4805Bf971474F9493AdAE08b144ed55159Cf6cD"
detected_at: "2026-12-19T06:00:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/76=1.11 (need >=2)"
margin_diff: -0.895
margin_diff_pct: -44.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.548
max_drawdown_pct: 0.0
chg_30m_pct: 22.548
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.122
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2172 WHOSRIGHT

Coin: [[WHOSRIGHT-b480f6cd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/76=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $38,876 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/76=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.548%, max drawdown 0.0%, 30m change 22.548%, first touch TP, hypothetical exit TP 20.122% → WIN
