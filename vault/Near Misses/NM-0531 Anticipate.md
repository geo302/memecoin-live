---
near_miss: "NM-0531"
symbol: "Anticipate"
contract: "0x92D46874FBcE278Bb7e9d37Edc140930eB15E095"
detected_at: "2026-12-12T20:25:43-05:00"
failed_check: "F1"
failed_detail: "5m +575% (need +50..+300), 1h +575% (need <= +3500)"
margin_diff: 275.0
margin_diff_pct: 91.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.302
chg_30m_pct: -0.767
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.732
hypothetical_outcome: "LOSS"
smart_wallet_count: 18
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0531 Anticipate

Coin: [[Anticipate-92d4e095]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +575% (need +50..+300), 1h +575% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +575% (need +50..+300), 1h +575% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $24,755 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/31=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.302%, 30m change -0.767%, first touch neither, hypothetical exit F6_TIME -2.732% → LOSS
