---
near_miss: "NM-4670"
symbol: "DOGEMAS"
contract: "0x21d239B9fC5688771EBCfC05c2BFafA3B8a7Cb07"
detected_at: "2026-12-25T08:52:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/54=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.475
max_drawdown_pct: 0.0
chg_30m_pct: 19.475
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.054
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4670 DOGEMAS

Coin: [[DOGEMAS-21d2cb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/54=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $42,654 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/54=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.475%, max drawdown 0.0%, 30m change 19.475%, first touch neither, hypothetical exit BREAKEVEN -1.054% → LOSS
