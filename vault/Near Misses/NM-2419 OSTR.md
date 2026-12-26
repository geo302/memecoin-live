---
near_miss: "NM-2419"
symbol: "OSTR"
contract: "0x80B77109aDdED0F98ba7505eFCAfe3c5362a1cFE"
detected_at: "2026-12-19T18:12:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/72=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.852
max_drawdown_pct: 0.0
chg_30m_pct: 11.852
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.637
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2419 OSTR

Coin: [[OSTR-80b71cfe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/72=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $39,001 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/72=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.852%, max drawdown 0.0%, 30m change 11.852%, first touch neither, hypothetical exit TIME_30M 9.637% → WIN
