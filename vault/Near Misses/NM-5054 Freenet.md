---
near_miss: "NM-5054"
symbol: "Freenet"
contract: "0x7E498061652c8c78f746A0D28fB0E83C79827E81"
detected_at: "2026-12-26T07:31:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/53=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.737
max_drawdown_pct: -3.434
chg_30m_pct: 9.08
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 6.92
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5054 Freenet

Coin: [[Freenet-7e497e81]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/53=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $40,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/53=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.737%, max drawdown -3.434%, 30m change 9.08%, first touch neither, hypothetical exit TIME_30M 6.92% → WIN
