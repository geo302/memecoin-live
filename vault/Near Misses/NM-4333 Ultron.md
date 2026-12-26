---
near_miss: "NM-4333"
symbol: "Ultron"
contract: "0xF22298169dDd5d21b3426c6B423c749679F54E12"
detected_at: "2026-12-24T13:17:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/55=1.07 (need >=2)"
margin_diff: -0.927
margin_diff_pct: -46.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.872
max_drawdown_pct: 0.0
chg_30m_pct: 23.872
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.419
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4333 Ultron

Coin: [[Ultron-f2224e12]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/55=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,952 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/55=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.872%, max drawdown 0.0%, 30m change 23.872%, first touch TP, hypothetical exit TP 21.419% → WIN
