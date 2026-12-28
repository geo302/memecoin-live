---
near_miss: "NM-2013"
symbol: "SantaHat"
contract: "0x4752b6E4514da1E24c0ae69a541117aFe32ce9b1"
detected_at: "2026-12-18T22:32:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 113/74=1.53 (need >=2)"
margin_diff: -0.473
margin_diff_pct: -23.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.718
chg_30m_pct: -7.718
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.545
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2013 SantaHat

Coin: [[SantaHat-4752e9b1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 113/74=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +625% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] PASS: liq $27,256 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 113/74=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.718%, 30m change -7.718%, first touch neither, hypothetical exit F6_TIME -9.545% → LOSS
