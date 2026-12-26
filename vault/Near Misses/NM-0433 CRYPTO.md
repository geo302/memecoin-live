---
near_miss: "NM-0433"
symbol: "CRYPTO"
contract: "0x0F2094F8BeA14fb2B67C6D57c2B305636ed4fc01"
detected_at: "2026-12-11T18:54:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 728/468=1.56 (need >=2)"
margin_diff: -0.444
margin_diff_pct: -22.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.404
max_drawdown_pct: -84.303
chg_30m_pct: -64.779
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.645
hypothetical_outcome: "LOSS"
smart_wallet_count: 1
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0433 CRYPTO

Coin: [[CRYPTO-0f20fc01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 728/468=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +288% (need +50..+300), 1h +996% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.18 (need >=0.82)
- [[Rule F3]] PASS: liq $29,788 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 728/468=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.404%, max drawdown -84.303%, 30m change -64.779%, first touch SL, hypothetical exit STOP -12.645% → LOSS
