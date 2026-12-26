---
near_miss: "NM-3938"
symbol: "DREAM"
contract: "0x6d913500d15A7FFe75B917b97d7e8AebcfdD062C"
detected_at: "2026-12-23T14:10:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/61=1.30 (need >=2)"
margin_diff: -0.705
margin_diff_pct: -35.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.502
max_drawdown_pct: 0.0
chg_30m_pct: 25.993
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.66
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3938 DREAM

Coin: [[DREAM-6d91062c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/61=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $38,947 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/61=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.502%, max drawdown 0.0%, 30m change 25.993%, first touch TP, hypothetical exit TP 40.66% → WIN
