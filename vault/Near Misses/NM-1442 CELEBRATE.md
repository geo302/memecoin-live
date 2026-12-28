---
near_miss: "NM-1442"
symbol: "CELEBRATE"
contract: "0x6A9b3f2c2B88b0417aedAa8C6A7F0363879CcCcC"
detected_at: "2026-12-17T12:07:12-05:00"
failed_check: "F1"
failed_detail: "5m +1405% (need +50..+300), 1h +1405% (need <= +3500)"
margin_diff: 1105.0
margin_diff_pct: 368.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -66.562
chg_30m_pct: -62.165
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -25.153
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-1442 CELEBRATE

Coin: [[CELEBRATE-6a9bcccc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +1405% (need +50..+300), 1h +1405% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +1405% (need +50..+300), 1h +1405% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $34,583 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 233/58=4.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -66.562%, 30m change -62.165%, first touch SL, hypothetical exit STOP -25.153% → LOSS
