---
near_miss: "NM-4377"
symbol: "eˣball"
contract: "0x032b1E0ceBdf3683C9014c1e0B00B487f12dCDb4"
detected_at: "2026-12-24T15:47:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/51=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.245
max_drawdown_pct: 0.0
chg_30m_pct: 21.245
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.844
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4377 eball

Coin: [[eball-032bcdb4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/51=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,015 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/51=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.245%, max drawdown 0.0%, 30m change 21.245%, first touch TP, hypothetical exit TP 18.844% → WIN
