---
near_miss: "NM-1505"
symbol: "POPDOG"
contract: "0x74aBbD03Ff61E7DF591B502Fb1df2BF106703377"
detected_at: "2026-12-17T15:47:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/70=1.11 (need >=2)"
margin_diff: -0.886
margin_diff_pct: -44.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.701
max_drawdown_pct: 0.0
chg_30m_pct: 3.701
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.648
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1505 POPDOG

Coin: [[POPDOG-74ab3377]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/70=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,143 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/70=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.701%, max drawdown 0.0%, 30m change 3.701%, first touch neither, hypothetical exit F6_TIME 1.648% → WIN
