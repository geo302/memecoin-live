---
near_miss: "NM-0350"
symbol: "Gaberil"
contract: "0xa79881A57dADa04D8E59a42599A542E7d797309D"
detected_at: "2026-12-09T20:29:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 240/155=1.55 (need >=2)"
margin_diff: -0.452
margin_diff_pct: -22.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.231
max_drawdown_pct: -22.436
chg_30m_pct: 18.206
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -14.138
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0350 Gaberil

Coin: [[Gaberil-a798309d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 240/155=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +77.44% (need +50..+300), 1h +966% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.37 (need >=0.82)
- [[Rule F3]] PASS: liq $25,107 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 240/155=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 55.231%, max drawdown -22.436%, 30m change 18.206%, first touch SL, hypothetical exit BREAKEVEN -14.138% → LOSS
