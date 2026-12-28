---
near_miss: "NM-0461"
symbol: "echo"
contract: "0x36DE37C5b9Cb2DD54Dc8793Bb0aa855f95A9b3F5"
detected_at: "2026-12-12T09:45:42-05:00"
failed_check: "F1"
failed_detail: "5m +490% (need +50..+300), 1h +490% (need <= +3500)"
margin_diff: 190.0
margin_diff_pct: 63.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.665
max_drawdown_pct: -7.268
chg_30m_pct: 0.665
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.329
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0461 echo

Coin: [[echo-36deb3f5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +490% (need +50..+300), 1h +490% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +490% (need +50..+300), 1h +490% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $23,368 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/26=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.665%, max drawdown -7.268%, 30m change 0.665%, first touch neither, hypothetical exit F6_TIME -1.329% → LOSS
