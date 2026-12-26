---
near_miss: "NM-1098"
symbol: "BROK"
contract: "0x0E8CAe200F29437A5b8Ed10F29Ed818c1965F828"
detected_at: "2026-12-16T12:16:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/64=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.813
max_drawdown_pct: 0.0
chg_30m_pct: 24.813
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.341
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1098 BROK

Coin: [[BROK-0e8cf828]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/64=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $30,832 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/64=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.813%, max drawdown 0.0%, 30m change 24.813%, first touch TP, hypothetical exit TP 22.341% → WIN
