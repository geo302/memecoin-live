---
near_miss: "NM-4483"
symbol: "call"
contract: "0xBA826A31255f1B86446486024F37Aaa91163BE73"
detected_at: "2026-12-24T21:36:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/58=1.34 (need >=2)"
margin_diff: -0.655
margin_diff_pct: -32.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.969
max_drawdown_pct: 0.0
chg_30m_pct: 2.268
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.243
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4483 call

Coin: [[call-ba82be73]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/58=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $42,767 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/58=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.969%, max drawdown 0.0%, 30m change 2.268%, first touch neither, hypothetical exit BREAKEVEN 0.243% → WIN
