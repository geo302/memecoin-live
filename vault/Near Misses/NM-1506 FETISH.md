---
near_miss: "NM-1506"
symbol: "FETISH"
contract: "0xE080CF292a3a6D16a5a919a89A41d7fb3f022692"
detected_at: "2026-12-17T15:50:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/90=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.872
max_drawdown_pct: 0.0
chg_30m_pct: 20.872
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.479
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1506 FETISH

Coin: [[FETISH-e0802692]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/90=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $35,395 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/90=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.872%, max drawdown 0.0%, 30m change 20.872%, first touch neither, hypothetical exit TIME_30M 18.479% → WIN
