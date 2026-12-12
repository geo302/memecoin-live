---
near_miss: "NM-0278"
symbol: "Quant"
contract: "0x7312944921D6843f2d04CDA1aD33f4a7B762FC01"
detected_at: "2026-12-08T10:20:35-05:00"
failed_check: "F1"
failed_detail: "5m +887% (need +50..+300), 1h +887% (need <= +3500)"
margin_diff: 587.0
margin_diff_pct: 195.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 152.841
max_drawdown_pct: -57.911
chg_30m_pct: 96.045
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.354
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0278 Quant

Coin: [[Quant-7312fc01]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +887% (need +50..+300), 1h +887% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +887% (need +50..+300), 1h +887% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] PASS: liq $22,981 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 117/42=2.79 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 152.841%, max drawdown -57.911%, 30m change 96.045%, first touch SL, hypothetical exit STOP -13.354% → LOSS
