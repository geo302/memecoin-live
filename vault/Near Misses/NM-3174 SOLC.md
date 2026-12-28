---
near_miss: "NM-3174"
symbol: "SOLC"
contract: "0x1aBe4B52f43c409B4b97114e85f3FD75eea6cDE0"
detected_at: "2026-12-21T13:58:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/79=1.11 (need >=2)"
margin_diff: -0.886
margin_diff_pct: -44.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.69
max_drawdown_pct: 0.0
chg_30m_pct: 25.69
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.977
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3174 SOLC

Coin: [[SOLC-1abecde0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/79=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $36,763 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/79=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.69%, max drawdown 0.0%, 30m change 25.69%, first touch TP, hypothetical exit TP 21.977% → WIN
