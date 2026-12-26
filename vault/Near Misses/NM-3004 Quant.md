---
near_miss: "NM-3004"
symbol: "Quant"
contract: "0x1C999E603d107c4b2C5e0155F502a21FeE1bB399"
detected_at: "2026-12-21T01:54:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/89=1.03 (need >=2)"
margin_diff: -0.966
margin_diff_pct: -48.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.659
chg_30m_pct: -9.659
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.448
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3004 Quant

Coin: [[Quant-1c99b399]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/89=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.22 (need >=0.82)
- [[Rule F3]] PASS: liq $37,684 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/89=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.659%, 30m change -9.659%, first touch SL, hypothetical exit STOP -11.448% → LOSS
