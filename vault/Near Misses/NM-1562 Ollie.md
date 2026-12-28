---
near_miss: "NM-1562"
symbol: "Ollie"
contract: "0xf0f1017a169918D8C3353A6BdAdDD686C112254d"
detected_at: "2026-12-17T18:54:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/71=1.27 (need >=2)"
margin_diff: -0.732
margin_diff_pct: -36.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.846
max_drawdown_pct: 0.0
chg_30m_pct: 29.846
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.275
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1562 Ollie

Coin: [[Ollie-f0f1254d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/71=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $34,362 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/71=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.846%, max drawdown 0.0%, 30m change 29.846%, first touch TP, hypothetical exit TP 27.275% → WIN
