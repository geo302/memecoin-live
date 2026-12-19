---
near_miss: "NM-0657"
symbol: "MEH"
contract: "0xE63626FbF845cC7Cf3Fc9BA14D1c480FBC4ecb07"
detected_at: "2026-12-13T20:15:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 356/235=1.51 (need >=2)"
margin_diff: -0.485
margin_diff_pct: -24.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.313
max_drawdown_pct: -13.025
chg_30m_pct: 27.602
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.864
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0657 MEH

Coin: [[MEH-e636cb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 356/235=1.51 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.54% (need +50..+300), 1h +396% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.84 (need >=0.82)
- [[Rule F3]] PASS: liq $51,000 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 356/235=1.51 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 30.313%, max drawdown -13.025%, 30m change 27.602%, first touch SL, hypothetical exit BREAKEVEN 0.864% → WIN
