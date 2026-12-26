---
near_miss: "NM-2460"
symbol: "INSTAR"
contract: "0x493b3d514E7BC9c395b940E3aff30d5B93673b53"
detected_at: "2026-12-19T20:15:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/59=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.499
max_drawdown_pct: 0.0
chg_30m_pct: 34.499
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.835
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2460 INSTAR

Coin: [[INSTAR-493b3b53]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/59=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $37,788 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/59=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.499%, max drawdown 0.0%, 30m change 34.499%, first touch TP, hypothetical exit TP 31.835% → WIN
