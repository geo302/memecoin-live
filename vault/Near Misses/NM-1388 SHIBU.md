---
near_miss: "NM-1388"
symbol: "SHIBU"
contract: "0x3e1Bd3120f59aACB1E5d518eA97aD7a92968437d"
detected_at: "2026-12-17T08:27:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/69=1.03 (need >=2)"
margin_diff: -0.971
margin_diff_pct: -48.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.424
max_drawdown_pct: 0.0
chg_30m_pct: 13.424
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.178
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1388 SHIBU

Coin: [[SHIBU-3e1b437d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/69=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $32,841 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/69=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.424%, max drawdown 0.0%, 30m change 13.424%, first touch neither, hypothetical exit TIME_30M 11.178% → WIN
