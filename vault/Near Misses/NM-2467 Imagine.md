---
near_miss: "NM-2467"
symbol: "Imagine"
contract: "0x05e9e2faf84188aC09e69bfAd88E9829b0c6994c"
detected_at: "2026-12-19T20:36:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/70=1.17 (need >=2)"
margin_diff: -0.829
margin_diff_pct: -41.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.859
max_drawdown_pct: 0.0
chg_30m_pct: 11.859
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.644
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2467 Imagine

Coin: [[Imagine-05e9994c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/70=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $42,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/70=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.859%, max drawdown 0.0%, 30m change 11.859%, first touch neither, hypothetical exit TIME_30M 9.644% → WIN
