---
near_miss: "NM-4305"
symbol: "KEKIUS"
contract: "0xE60F74f860f3F9f2583c7DFcD1ca08D7f227356E"
detected_at: "2026-12-24T11:31:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/49=1.20 (need >=2)"
margin_diff: -0.796
margin_diff_pct: -39.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.393
max_drawdown_pct: 0.0
chg_30m_pct: 43.393
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.986
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4305 KEKIUS

Coin: [[KEKIUS-e60f356e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/49=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,322 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/49=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.393%, max drawdown 0.0%, 30m change 43.393%, first touch TP, hypothetical exit TP 23.986% → WIN
