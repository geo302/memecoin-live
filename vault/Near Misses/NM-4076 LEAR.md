---
near_miss: "NM-4076"
symbol: "LEAR"
contract: "0x2928965a8628EedebA102ace21451d48A971616c"
detected_at: "2026-12-23T22:56:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/56=1.20 (need >=2)"
margin_diff: -0.804
margin_diff_pct: -40.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.662
max_drawdown_pct: 0.0
chg_30m_pct: 41.662
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.228
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4076 LEAR

Coin: [[LEAR-2928616c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/56=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $39,074 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/56=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.662%, max drawdown 0.0%, 30m change 41.662%, first touch TP, hypothetical exit TP 26.228% → WIN
