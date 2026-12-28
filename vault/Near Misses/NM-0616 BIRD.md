---
near_miss: "NM-0616"
symbol: "BIRD"
contract: "0x78f1331AB5835A3B95B1ff5e99edB36B10d6251F"
detected_at: "2026-12-13T09:33:11-05:00"
failed_check: "F1"
failed_detail: "5m +488% (need +50..+300), 1h +488% (need <= +3500)"
margin_diff: 188.0
margin_diff_pct: 62.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.056
max_drawdown_pct: 0.0
chg_30m_pct: 2.457
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.428
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0616 BIRD

Coin: [[BIRD-78f1251f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +488% (need +50..+300), 1h +488% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +488% (need +50..+300), 1h +488% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $23,343 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/29=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.056%, max drawdown 0.0%, 30m change 2.457%, first touch neither, hypothetical exit BREAKEVEN 0.428% → WIN
