---
near_miss: "NM-3331"
symbol: "Pilly"
contract: "0x11743F99c1b224920C77BB1FeaA0B8fD8F0767D0"
detected_at: "2026-12-22T00:02:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 52/49=1.06 (need >=2)"
margin_diff: -0.939
margin_diff_pct: -46.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.523
max_drawdown_pct: 0.0
chg_30m_pct: 43.523
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.647
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3331 Pilly

Coin: [[Pilly-117467d0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 52/49=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $33,708 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 52/49=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.523%, max drawdown 0.0%, 30m change 43.523%, first touch TP, hypothetical exit TP 23.647% → WIN
