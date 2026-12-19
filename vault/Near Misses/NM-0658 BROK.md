---
near_miss: "NM-0658"
symbol: "BROK"
contract: "0x02EA7317b68AbB4e5f855FBa5f50DEe22b0Efb07"
detected_at: "2026-12-13T20:49:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/42=1.93 (need >=2)"
margin_diff: -0.071
margin_diff_pct: -3.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 166.901
max_drawdown_pct: 0.0
chg_30m_pct: 166.901
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.677
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0658 BROK

Coin: [[BROK-02eafb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/42=1.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.67% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $30,503 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/42=1.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 166.901%, max drawdown 0.0%, 30m change 166.901%, first touch TP, hypothetical exit TP 25.677% → WIN
