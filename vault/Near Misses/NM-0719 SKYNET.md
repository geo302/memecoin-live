---
near_miss: "NM-0719"
symbol: "SKYNET"
contract: "0xf0570245819299e83492d562a5063e7E210939A6"
detected_at: "2026-12-14T18:45:59-05:00"
failed_check: "F1"
failed_detail: "5m +479% (need +50..+300), 1h +479% (need <= +3500)"
margin_diff: 179.0
margin_diff_pct: 59.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.584
max_drawdown_pct: -10.626
chg_30m_pct: 11.584
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.396
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0719 SKYNET

Coin: [[SKYNET-f05739a6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +479% (need +50..+300), 1h +479% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +479% (need +50..+300), 1h +479% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $21,646 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 68/34=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.584%, max drawdown -10.626%, 30m change 11.584%, first touch SL, hypothetical exit STOP -12.396% → LOSS
