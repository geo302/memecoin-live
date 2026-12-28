---
near_miss: "NM-0586"
symbol: "PRINTER"
contract: "0x0d98776749245E6d10b72E7c4Fd2Fe34a9984a7a"
detected_at: "2026-12-13T05:16:09-05:00"
failed_check: "F1"
failed_detail: "5m +550% (need +50..+300), 1h +550% (need <= +3500)"
margin_diff: 250.0
margin_diff_pct: 83.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.921
max_drawdown_pct: 0.0
chg_30m_pct: 2.461
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.432
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0586 PRINTER

Coin: [[PRINTER-0d984a7a]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +550% (need +50..+300), 1h +550% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +550% (need +50..+300), 1h +550% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $24,575 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 71/35=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.921%, max drawdown 0.0%, 30m change 2.461%, first touch neither, hypothetical exit F6_TIME 0.432% → WIN
