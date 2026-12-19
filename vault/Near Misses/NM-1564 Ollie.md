---
near_miss: "NM-1564"
symbol: "Ollie"
contract: "0x157A3647d4C6c1467E37452Ec63B6675F89b4C83"
detected_at: "2026-12-17T19:00:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/70=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.617
chg_30m_pct: -3.161
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.406
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1564 Ollie

Coin: [[Ollie-157a4c83]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/70=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $35,875 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/70=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.617%, 30m change -3.161%, first touch SL, hypothetical exit STOP -11.406% → LOSS
