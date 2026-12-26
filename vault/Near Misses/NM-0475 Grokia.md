---
near_miss: "NM-0475"
symbol: "Grokia"
contract: "0xd5f92c86dd59Ad82FE8643F52A59115b08Ce449a"
detected_at: "2026-12-12T12:06:16-05:00"
failed_check: "F1"
failed_detail: "5m +526% (need +50..+300), 1h +526% (need <= +3500)"
margin_diff: 226.0
margin_diff_pct: 75.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.785
max_drawdown_pct: -3.985
chg_30m_pct: -3.985
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.886
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0475 Grokia

Coin: [[Grokia-d5f9449a]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +526% (need +50..+300), 1h +526% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +526% (need +50..+300), 1h +526% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $23,989 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/25=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.785%, max drawdown -3.985%, 30m change -3.985%, first touch neither, hypothetical exit F6_TIME -5.886% → LOSS
