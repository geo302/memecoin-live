---
near_miss: "NM-1396"
symbol: "Famelack"
contract: "0x5A35A01482e55a8E8cb81061010826B744287E90"
detected_at: "2026-12-17T09:00:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/64=1.27 (need >=2)"
margin_diff: -0.734
margin_diff_pct: -36.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.509
max_drawdown_pct: 0.0
chg_30m_pct: 2.911
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.873
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1396 Famelack

Coin: [[Famelack-5a357e90]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/64=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $39,059 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/64=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.509%, max drawdown 0.0%, 30m change 2.911%, first touch neither, hypothetical exit F6_TIME 0.873% → WIN
