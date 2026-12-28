---
near_miss: "NM-0735"
symbol: "LUCI"
contract: "0xb886185e5ac265c8b0b1dC993413b0085655FB84"
detected_at: "2026-12-15T06:10:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/69=1.09 (need >=2)"
margin_diff: -0.913
margin_diff_pct: -45.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.426
max_drawdown_pct: 0.0
chg_30m_pct: 25.426
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.943
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0735 LUCI

Coin: [[LUCI-b886fb84]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/69=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $32,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/69=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.426%, max drawdown 0.0%, 30m change 25.426%, first touch TP, hypothetical exit TP 22.943% → WIN
