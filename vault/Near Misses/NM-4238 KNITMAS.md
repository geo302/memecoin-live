---
near_miss: "NM-4238"
symbol: "KNITMAS"
contract: "0xC660De5EA6589b531231818185EfcE7085141223"
detected_at: "2026-12-24T07:29:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/46=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.753
max_drawdown_pct: 0.0
chg_30m_pct: 51.753
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.748
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4238 KNITMAS

Coin: [[KNITMAS-c6601223]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/46=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $41,129 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/46=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.753%, max drawdown 0.0%, 30m change 51.753%, first touch TP, hypothetical exit TP 48.748% → WIN
