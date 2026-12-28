---
near_miss: "NM-5111"
symbol: "Happyfeet"
contract: "0xe0a54fe4795496bb1db1ffa74a59414a21298858"
detected_at: "2026-12-26T11:09:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/48=1.46 (need >=2)"
margin_diff: -0.542
margin_diff_pct: -27.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.596
max_drawdown_pct: 0.0
chg_30m_pct: 62.596
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.574
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5111 Happyfeet

Coin: [[Happyfeet-e0a58858]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/48=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +104.77% (need +50..+300), 1h +104.77% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,194 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/48=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.596%, max drawdown 0.0%, 30m change 62.596%, first touch TP, hypothetical exit TP 38.574% → WIN
