---
near_miss: "NM-0781"
symbol: "ORIGAMI"
contract: "0xFF5E67041f71A3681917ECDA514f767a2EE0F079"
detected_at: "2026-12-15T10:00:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/71=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.167
max_drawdown_pct: -4.63
chg_30m_pct: 9.33
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.165
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0781 ORIGAMI

Coin: [[ORIGAMI-ff5ef079]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/71=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $34,787 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/71=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.167%, max drawdown -4.63%, 30m change 9.33%, first touch neither, hypothetical exit TIME_30M 7.165% → WIN
