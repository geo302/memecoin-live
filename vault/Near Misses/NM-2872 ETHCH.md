---
near_miss: "NM-2872"
symbol: "ETHCH"
contract: "0x5D161e6908D398c43FE7b6A855398215dBb119c5"
detected_at: "2026-12-20T17:06:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/86=1.15 (need >=2)"
margin_diff: -0.849
margin_diff_pct: -42.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.851
chg_30m_pct: -9.851
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.637
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2872 ETHCH

Coin: [[ETHCH-5d1619c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/86=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $41,007 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/86=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.851%, 30m change -9.851%, first touch SL, hypothetical exit STOP -11.637% → LOSS
