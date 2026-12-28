---
near_miss: "NM-4164"
symbol: "GOAT"
contract: "0x88DDF654CE05253F0389f0695ec08398897A1faB"
detected_at: "2026-12-24T03:33:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/72=1.29 (need >=2)"
margin_diff: -0.708
margin_diff_pct: -35.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.198
max_drawdown_pct: -6.855
chg_30m_pct: 8.198
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.056
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4164 GOAT

Coin: [[GOAT-88dd1fab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/72=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +267% (need +50..+300), 1h +267% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $45,084 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/72=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.198%, max drawdown -6.855%, 30m change 8.198%, first touch neither, hypothetical exit F6_TIME 6.056% → WIN
