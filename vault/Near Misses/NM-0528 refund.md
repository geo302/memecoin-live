---
near_miss: "NM-0528"
symbol: "refund"
contract: "0x8cc7E5971325b4894582be31240CB7FCB7E934F4"
detected_at: "2026-12-12T20:02:08-05:00"
failed_check: "F1"
failed_detail: "5m +543% (need +50..+300), 1h +543% (need <= +3500)"
margin_diff: 243.0
margin_diff_pct: 81.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.042
max_drawdown_pct: -6.326
chg_30m_pct: 0.463
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.526
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0528 refund

Coin: [[refund-8cc734f4]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +543% (need +50..+300), 1h +543% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +543% (need +50..+300), 1h +543% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $24,195 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/27=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.042%, max drawdown -6.326%, 30m change 0.463%, first touch neither, hypothetical exit F6_TIME -1.526% → LOSS
