---
near_miss: "NM-2764"
symbol: "NISEAI"
contract: "0x11d212b18d38B51a906B6F1427b5A20f8f5521c0"
detected_at: "2026-12-20T12:13:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/56=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.725
max_drawdown_pct: 0.0
chg_30m_pct: 26.274
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.136
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2764 NISEAI

Coin: [[NISEAI-11d221c0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/56=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,977 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/56=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.725%, max drawdown 0.0%, 30m change 26.274%, first touch TP, hypothetical exit TP 28.136% → WIN
