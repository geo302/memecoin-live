---
near_miss: "NM-3946"
symbol: "Ollie"
contract: "0x7d3fa69A525CCC64EA870b63D1D97C6164557c36"
detected_at: "2026-12-23T14:49:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/56=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.652
max_drawdown_pct: 0.0
chg_30m_pct: 48.652
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.996
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3946 Ollie

Coin: [[Ollie-7d3f7c36]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/56=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,770 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/56=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.652%, max drawdown 0.0%, 30m change 48.652%, first touch TP, hypothetical exit TP 21.996% → WIN
