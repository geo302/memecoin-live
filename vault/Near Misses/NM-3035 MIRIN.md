---
near_miss: "NM-3035"
symbol: "MIRIN"
contract: "0x1597062Baf7a1eB1488f9Cf3b8069B02dAC74aa0"
detected_at: "2026-12-21T05:14:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/69=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.456
max_drawdown_pct: -3.507
chg_30m_pct: 39.95
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.616
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3035 MIRIN

Coin: [[MIRIN-15974aa0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/69=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,849 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/69=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.456%, max drawdown -3.507%, 30m change 39.95%, first touch TP, hypothetical exit TP 40.616% → WIN
