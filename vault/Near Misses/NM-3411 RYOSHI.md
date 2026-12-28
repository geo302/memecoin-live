---
near_miss: "NM-3411"
symbol: "RYOSHI"
contract: "0x8030b9d55188CfdEFe32316842cf847f0CB84b07"
detected_at: "2026-12-22T04:51:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 194/111=1.75 (need >=2)"
margin_diff: -0.252
margin_diff_pct: -12.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.722
max_drawdown_pct: -7.806
chg_30m_pct: 11.431
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -9.632
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3411 RYOSHI

Coin: [[RYOSHI-80304b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 194/111=1.75 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +60.25% (need +50..+300), 1h +326% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.55 (need >=0.82)
- [[Rule F3]] PASS: liq $46,102 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 194/111=1.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.722%, max drawdown -7.806%, 30m change 11.431%, first touch TP, hypothetical exit BREAKEVEN -9.632% → LOSS
