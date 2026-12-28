---
near_miss: "NM-5271"
symbol: "Cryptokoin"
contract: "0x91b37fFBCBa115c410C4BA59D61C244bC8f42730"
detected_at: "2026-12-26T19:26:16-05:00"
failed_check: "F1"
failed_detail: "5m +367% (need +50..+300), 1h +367% (need <= +3500)"
margin_diff: 67.0
margin_diff_pct: 22.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.531
chg_30m_pct: -5.452
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.303
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5271 Cryptokoin

Coin: [[Cryptokoin-91b32730]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +367% (need +50..+300), 1h +367% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +367% (need +50..+300), 1h +367% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $22,254 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 62/28=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.531%, 30m change -5.452%, first touch SL, hypothetical exit STOP -12.303% → LOSS
