---
near_miss: "NM-0588"
symbol: "PRINTER"
contract: "0x22E3891BE1Bdd410ff17e06C4766EaC2B0B6ce66"
detected_at: "2026-12-13T05:46:45-05:00"
failed_check: "F1"
failed_detail: "5m +472% (need +50..+300), 1h +472% (need <= +3500)"
margin_diff: 172.0
margin_diff_pct: 57.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.35
max_drawdown_pct: 0.0
chg_30m_pct: 11.491
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.284
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0588 PRINTER

Coin: [[PRINTER-22e3ce66]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +472% (need +50..+300), 1h +472% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +472% (need +50..+300), 1h +472% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $22,896 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/26=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.35%, max drawdown 0.0%, 30m change 11.491%, first touch neither, hypothetical exit TIME_30M 9.284% → WIN
