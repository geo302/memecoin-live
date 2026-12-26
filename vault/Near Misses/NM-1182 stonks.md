---
near_miss: "NM-1182"
symbol: "stonks"
contract: "0xc008731a9CA7E38302f40980174a0A056A59b8ee"
detected_at: "2026-12-16T18:30:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/67=1.13 (need >=2)"
margin_diff: -0.866
margin_diff_pct: -43.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.407
max_drawdown_pct: 0.0
chg_30m_pct: 6.407
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.3
hypothetical_outcome: "WIN"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1182 stonks

Coin: [[stonks-c008b8ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/67=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,144 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/67=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.407%, max drawdown 0.0%, 30m change 6.407%, first touch neither, hypothetical exit F6_TIME 4.3% → WIN
