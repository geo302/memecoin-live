---
near_miss: "NM-0439"
symbol: "ENERGY"
contract: "0x303e669b9722a54345860c6bddb6E2E64B986C01"
detected_at: "2026-12-11T20:07:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 2455/1872=1.31 (need >=2)"
margin_diff: -0.689
margin_diff_pct: -34.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.234
max_drawdown_pct: -37.115
chg_30m_pct: 29.234
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -10.471
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0439 ENERGY

Coin: [[ENERGY-303e6c01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 2455/1872=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.66% (need +50..+300), 1h +3038% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 6.85 (need >=0.82)
- [[Rule F3]] PASS: liq $42,061 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 2455/1872=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 29.234%, max drawdown -37.115%, 30m change 29.234%, first touch SL, hypothetical exit BREAKEVEN -10.471% → LOSS
