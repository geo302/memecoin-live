---
near_miss: "NM-5376"
symbol: "TrumpIRA"
contract: "0x9607257A9d843CD9281C44C82255d27E89c4B4E6"
detected_at: "2026-12-27T01:52:22-05:00"
failed_check: "F1"
failed_detail: "5m +411% (need +50..+300), 1h +411% (need <= +3500)"
margin_diff: 111.0
margin_diff_pct: 37.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -18.677
chg_30m_pct: -4.96
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.288
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5376 TrumpIRA

Coin: [[TrumpIRA-9607b4e6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +411% (need +50..+300), 1h +411% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +411% (need +50..+300), 1h +411% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $23,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 67/29=2.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -18.677%, 30m change -4.96%, first touch SL, hypothetical exit STOP -20.288% → LOSS
