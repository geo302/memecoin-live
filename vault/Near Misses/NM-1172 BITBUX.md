---
near_miss: "NM-1172"
symbol: "BITBUX"
contract: "0xbdDe03583c8E886DD5abbAa5e25EC1a8861b6cA8"
detected_at: "2026-12-16T17:55:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/90=1.04 (need >=2)"
margin_diff: -0.956
margin_diff_pct: -47.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.634
max_drawdown_pct: 0.0
chg_30m_pct: 27.634
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.106
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1172 BITBUX

Coin: [[BITBUX-bdde6ca8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/90=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $32,667 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/90=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.634%, max drawdown 0.0%, 30m change 27.634%, first touch TP, hypothetical exit TP 25.106% → WIN
