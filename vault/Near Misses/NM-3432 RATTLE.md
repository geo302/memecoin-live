---
near_miss: "NM-3432"
symbol: "RATTLE"
contract: "0x591Dd33C1A954735190497C4Ef689CEA665Bd81d"
detected_at: "2026-12-22T05:48:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 33/18=1.83 (need >=2)"
margin_diff: -0.167
margin_diff_pct: -8.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.648
max_drawdown_pct: -32.915
chg_30m_pct: 60.648
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -34.244
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3432 RATTLE

Coin: [[RATTLE-591dd81d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 33/18=1.83 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $35,198 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 33/18=1.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 60.648%, max drawdown -32.915%, 30m change 60.648%, first touch SL, hypothetical exit STOP -34.244% → LOSS
