---
near_miss: "NM-0920"
symbol: "Mimi"
contract: "0x64de83f942F1C7beC74DA0EF5c566dE7dAC6Ed42"
detected_at: "2026-12-15T21:25:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/74=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.482
max_drawdown_pct: 0.0
chg_30m_pct: 18.592
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.918
hypothetical_outcome: "WIN"
smart_wallet_count: 5
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0920 Mimi

Coin: [[Mimi-64deed42]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/74=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,471 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/74=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.482%, max drawdown 0.0%, 30m change 18.592%, first touch TP, hypothetical exit TP 26.918% → WIN
