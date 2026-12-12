---
near_miss: "NM-0357"
symbol: "VIRUS"
contract: "0xa33e357D058633cdB6dC1508C633491a651E5f85"
detected_at: "2026-12-10T01:43:01-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.218
margin_diff_pct: -26.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.408
max_drawdown_pct: 0.0
chg_30m_pct: 13.408
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.162
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0357 VIRUS

Coin: [[VIRUS-a33e5f85]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $22,617 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 86/40=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.408%, max drawdown 0.0%, 30m change 13.408%, first touch neither, hypothetical exit TIME_30M 11.162% → WIN
