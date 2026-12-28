---
near_miss: "NM-2410"
symbol: "INSTAR"
contract: "0x957D71FD80567dF656011215a10005e16bf0229E"
detected_at: "2026-12-19T17:50:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/61=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.56
max_drawdown_pct: 0.0
chg_30m_pct: 39.038
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.638
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2410 INSTAR

Coin: [[INSTAR-957d229e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/61=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $36,966 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/61=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.56%, max drawdown 0.0%, 30m change 39.038%, first touch TP, hypothetical exit TP 44.638% → WIN
