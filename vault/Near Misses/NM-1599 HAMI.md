---
near_miss: "NM-1599"
symbol: "HAMI"
contract: "0xee398B4B0D42F8be013DEd90FaD955239558e0B6"
detected_at: "2026-12-17T21:30:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/70=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.387
max_drawdown_pct: 0.0
chg_30m_pct: 15.125
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.845
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1599 HAMI

Coin: [[HAMI-ee39e0b6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/70=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $34,660 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/70=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.387%, max drawdown 0.0%, 30m change 15.125%, first touch TP, hypothetical exit TP 25.845% → WIN
