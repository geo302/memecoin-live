---
near_miss: "NM-3439"
symbol: "솔라나"
contract: "0x050dAE1d6995FdB544542a71dA5E1368D18809FA"
detected_at: "2026-12-22T06:10:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/70=1.24 (need >=2)"
margin_diff: -0.757
margin_diff_pct: -37.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.924
max_drawdown_pct: 0.0
chg_30m_pct: 21.924
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.51
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3439 coin

Coin: [[coin-050d09fa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/70=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $38,209 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/70=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.924%, max drawdown 0.0%, 30m change 21.924%, first touch TP, hypothetical exit TP 19.51% → WIN
