---
near_miss: "NM-1014"
symbol: "Calla"
contract: "0x09aa8Ad3b63FE5cC0A3d6FAeF093d47AD8A3740C"
detected_at: "2026-12-16T04:30:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/68=1.04 (need >=2)"
margin_diff: -0.956
margin_diff_pct: -47.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.875
max_drawdown_pct: 0.0
chg_30m_pct: 36.458
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.967
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1014 Calla

Coin: [[Calla-09aa740c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/68=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $30,713 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/68=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.875%, max drawdown 0.0%, 30m change 36.458%, first touch TP, hypothetical exit TP 43.967% → WIN
