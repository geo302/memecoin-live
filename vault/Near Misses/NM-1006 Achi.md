---
near_miss: "NM-1006"
symbol: "Achi"
contract: "0x67c641378952DfB813F1ECD921924d36671C0667"
detected_at: "2026-12-16T03:40:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/65=1.09 (need >=2)"
margin_diff: -0.908
margin_diff_pct: -45.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.682
max_drawdown_pct: 0.0
chg_30m_pct: 51.682
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.256
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1006 Achi

Coin: [[Achi-67c60667]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/65=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $31,856 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/65=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.682%, max drawdown 0.0%, 30m change 51.682%, first touch TP, hypothetical exit TP 44.256% → WIN
