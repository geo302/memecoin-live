---
near_miss: "NM-2695"
symbol: "KIN3TIQ"
contract: "0x6e80b418A35Ea449E81a828811c42F99cF95F17F"
detected_at: "2026-12-20T08:56:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/73=1.19 (need >=2)"
margin_diff: -0.808
margin_diff_pct: -40.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.614
max_drawdown_pct: 0.0
chg_30m_pct: 14.463
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.196
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2695 KIN3TIQ

Coin: [[KIN3TIQ-6e80f17f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/73=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $40,939 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/73=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.614%, max drawdown 0.0%, 30m change 14.463%, first touch neither, hypothetical exit TIME_30M 12.196% → WIN
