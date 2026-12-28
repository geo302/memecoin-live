---
near_miss: "NM-0977"
symbol: "Popcat"
contract: "0xe7fFdf2671d4b867635653B0E7d1716C7B235a15"
detected_at: "2026-12-16T01:54:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/80=1.04 (need >=2)"
margin_diff: -0.962
margin_diff_pct: -48.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.947
max_drawdown_pct: 0.0
chg_30m_pct: 3.749
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.695
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0977 Popcat

Coin: [[Popcat-e7ff5a15]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/80=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,965 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/80=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.947%, max drawdown 0.0%, 30m change 3.749%, first touch neither, hypothetical exit F6_TIME 1.695% → WIN
