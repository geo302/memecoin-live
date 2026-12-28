---
near_miss: "NM-3554"
symbol: "MONA"
contract: "0x7Ef71d3c65C3C5a395fdF83B199b60A316d354d0"
detected_at: "2026-12-22T13:55:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/51=1.25 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.398
max_drawdown_pct: 0.0
chg_30m_pct: 35.398
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.716
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3554 MONA

Coin: [[MONA-7ef754d0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/51=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,485 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/51=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.398%, max drawdown 0.0%, 30m change 35.398%, first touch TP, hypothetical exit TP 32.716% → WIN
