---
near_miss: "NM-1555"
symbol: "e/opt"
contract: "0xB28746ca12A17102fD7EA3F98EE03243A6e63E57"
detected_at: "2026-12-17T18:34:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/54=1.74 (need >=2)"
margin_diff: -0.259
margin_diff_pct: -12.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.028
chg_30m_pct: -3.028
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.948
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1555 eopt

Coin: [[eopt-b2873e57]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/54=1.74 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +632% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.46 (need >=0.82)
- [[Rule F3]] PASS: liq $25,534 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/54=1.74 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.028%, 30m change -3.028%, first touch neither, hypothetical exit F6_TIME -4.948% → LOSS
