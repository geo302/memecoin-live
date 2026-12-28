---
near_miss: "NM-2342"
symbol: "INSTAR"
contract: "0xd954865b6B088e3Ac7d9BCaBC979F71C66A7E082"
detected_at: "2026-12-19T14:10:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/69=1.09 (need >=2)"
margin_diff: -0.913
margin_diff_pct: -45.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.216
max_drawdown_pct: 0.0
chg_30m_pct: 15.216
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.934
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2342 INSTAR

Coin: [[INSTAR-d954e082]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/69=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $37,965 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/69=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.216%, max drawdown 0.0%, 30m change 15.216%, first touch neither, hypothetical exit TIME_30M 12.934% → WIN
