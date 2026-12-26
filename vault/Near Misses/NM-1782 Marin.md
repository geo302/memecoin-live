---
near_miss: "NM-1782"
symbol: "Marin"
contract: "0x979c3ca328fc63FA835FfC5a7566388A447d7076"
detected_at: "2026-12-18T10:40:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/69=1.14 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.048
max_drawdown_pct: -14.388
chg_30m_pct: 7.974
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.084
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1782 Marin

Coin: [[Marin-979c7076]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/69=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $38,452 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/69=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.048%, max drawdown -14.388%, 30m change 7.974%, first touch SL, hypothetical exit STOP -16.084% → LOSS
