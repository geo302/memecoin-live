---
near_miss: "NM-1004"
symbol: "Achi"
contract: "0xce8630eCAf658dA26Be511248Fa02DA4D208E9d5"
detected_at: "2026-12-16T03:30:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/59=1.15 (need >=2)"
margin_diff: -0.847
margin_diff_pct: -42.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.831
max_drawdown_pct: -2.848
chg_30m_pct: 32.831
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.879
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1004 Achi

Coin: [[Achi-ce86e9d5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/59=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $31,559 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/59=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.831%, max drawdown -2.848%, 30m change 32.831%, first touch TP, hypothetical exit TP 23.879% → WIN
