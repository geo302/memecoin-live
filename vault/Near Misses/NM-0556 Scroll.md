---
near_miss: "NM-0556"
symbol: "Scroll"
contract: "0x8fdcCfcB94Afc6E5A4dF7cc0A7920E4f2c7817Ca"
detected_at: "2026-12-13T00:17:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/45=1.80 (need >=2)"
margin_diff: -0.2
margin_diff_pct: -10.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -17.313
chg_30m_pct: -17.313
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.951
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0556 Scroll

Coin: [[Scroll-8fdc17ca]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/45=1.80 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +97.33% (need +50..+300), 1h +575% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] PASS: liq $25,087 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/45=1.80 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -17.313%, 30m change -17.313%, first touch SL, hypothetical exit STOP -18.951% → LOSS
