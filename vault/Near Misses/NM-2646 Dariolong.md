---
near_miss: "NM-2646"
symbol: "Dariolong"
contract: "0xF5c3b9B0b3A06Cbb9a4340FbC7d92830Efc56E1D"
detected_at: "2026-12-20T06:13:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 115/92=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.35
max_drawdown_pct: 0.0
chg_30m_pct: 20.793
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.279
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2646 Dariolong

Coin: [[Dariolong-f5c36e1d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 115/92=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +284% (need +50..+300), 1h +796% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.85 (need >=0.82)
- [[Rule F3]] PASS: liq $30,088 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 115/92=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.35%, max drawdown 0.0%, 30m change 20.793%, first touch TP, hypothetical exit TP 20.279% → WIN
