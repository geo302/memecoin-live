---
near_miss: "NM-4612"
symbol: "HELP"
contract: "0x925F5B5DA5202EC0bFB1823a3F99895d28217717"
detected_at: "2026-12-25T05:11:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/49=1.20 (need >=2)"
margin_diff: -0.796
margin_diff_pct: -39.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.481
max_drawdown_pct: 0.0
chg_30m_pct: 54.218
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.323
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4612 HELP

Coin: [[HELP-925f7717]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/49=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,496 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/49=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 59.481%, max drawdown 0.0%, 30m change 54.218%, first touch TP, hypothetical exit TP 56.323% → WIN
