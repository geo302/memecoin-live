---
near_miss: "NM-1108"
symbol: "BROK"
contract: "0xc52D2a3ED0c39FDd0C0510f06673483B28A6092F"
detected_at: "2026-12-16T13:02:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/70=1.21 (need >=2)"
margin_diff: -0.786
margin_diff_pct: -39.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.152
max_drawdown_pct: -12.182
chg_30m_pct: 7.879
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.921
hypothetical_outcome: "LOSS"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1108 BROK

Coin: [[BROK-c52d092f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/70=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,118 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/70=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.152%, max drawdown -12.182%, 30m change 7.879%, first touch SL, hypothetical exit STOP -13.921% → LOSS
