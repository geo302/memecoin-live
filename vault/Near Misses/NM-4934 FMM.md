---
near_miss: "NM-4934"
symbol: "FMM"
contract: "0x6903422D0A3b2D00c0f86EA1B5CBD1483515ee3C"
detected_at: "2026-12-26T00:34:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 98/90=1.09 (need >=2)"
margin_diff: -0.911
margin_diff_pct: -45.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.359
chg_30m_pct: -7.359
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.194
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4934 FMM

Coin: [[FMM-6903ee3c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 98/90=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.29 (need >=0.82)
- [[Rule F3]] PASS: liq $44,148 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 98/90=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.359%, 30m change -7.359%, first touch neither, hypothetical exit F6_TIME -9.194% → LOSS
