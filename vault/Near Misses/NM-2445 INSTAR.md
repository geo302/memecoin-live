---
near_miss: "NM-2445"
symbol: "INSTAR"
contract: "0x1D8764DaF2a76ee64E5662D89Ff2D89cCe3C3ed6"
detected_at: "2026-12-19T19:29:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/52=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.214
max_drawdown_pct: 0.0
chg_30m_pct: 8.214
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.071
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2445 INSTAR

Coin: [[INSTAR-1d873ed6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/52=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $36,239 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/52=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.214%, max drawdown 0.0%, 30m change 8.214%, first touch neither, hypothetical exit F6_TIME 6.071% → WIN
