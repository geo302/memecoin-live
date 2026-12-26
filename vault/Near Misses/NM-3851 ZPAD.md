---
near_miss: "NM-3851"
symbol: "ZPAD"
contract: "0x6a6cD5A827daC3894262B381C229ED9d0F5dEAb8"
detected_at: "2026-12-23T08:36:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/46=1.37 (need >=2)"
margin_diff: -0.63
margin_diff_pct: -31.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.072
chg_30m_pct: -10.725
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.754
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3851 ZPAD

Coin: [[ZPAD-6a6ceab8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/46=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,404 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/46=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.072%, 30m change -10.725%, first touch SL, hypothetical exit STOP -16.754% → LOSS
