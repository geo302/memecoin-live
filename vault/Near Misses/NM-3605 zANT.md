---
near_miss: "NM-3605"
symbol: "zANT"
contract: "0xc7DE2bE6680704978Ea20EAA4a8F44ffCE2897Ba"
detected_at: "2026-12-22T17:10:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/67=1.03 (need >=2)"
margin_diff: -0.97
margin_diff_pct: -48.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.196
max_drawdown_pct: 0.0
chg_30m_pct: 34.196
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.391
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3605 zANT

Coin: [[zANT-c7de97ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/67=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,103 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/67=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.196%, max drawdown 0.0%, 30m change 34.196%, first touch TP, hypothetical exit TP 22.391% → WIN
