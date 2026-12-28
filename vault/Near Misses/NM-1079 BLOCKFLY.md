---
near_miss: "NM-1079"
symbol: "BLOCKFLY"
contract: "0xf41Ba97b3Fac96dC4D3918F8f8cCCF4A947c42ad"
detected_at: "2026-12-16T10:17:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/60=1.23 (need >=2)"
margin_diff: -0.767
margin_diff_pct: -38.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.08
max_drawdown_pct: 0.0
chg_30m_pct: 12.08
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.86
hypothetical_outcome: "WIN"
smart_wallet_count: 4
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1079 BLOCKFLY

Coin: [[BLOCKFLY-f41b42ad]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/60=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $34,144 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/60=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.08%, max drawdown 0.0%, 30m change 12.08%, first touch neither, hypothetical exit TIME_30M 9.86% → WIN
