---
near_miss: "NM-4277"
symbol: "BIT"
contract: "0x26AAA015a3A1E4e35a641e44259231a182e0E909"
detected_at: "2026-12-24T09:29:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/47=1.23 (need >=2)"
margin_diff: -0.766
margin_diff_pct: -38.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.737
max_drawdown_pct: 0.0
chg_30m_pct: 59.737
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 54.466
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4277 BIT

Coin: [[BIT-26aae909]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/47=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $39,675 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/47=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 8.1%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 59.737%, max drawdown 0.0%, 30m change 59.737%, first touch TP, hypothetical exit TP 54.466% → WIN
