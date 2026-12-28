---
near_miss: "NM-1179"
symbol: "whale"
contract: "0x7441cCE8C05641D6C2F863841B92EA47CfED93CE"
detected_at: "2026-12-16T18:20:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/76=1.07 (need >=2)"
margin_diff: -0.934
margin_diff_pct: -46.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.823
max_drawdown_pct: 0.0
chg_30m_pct: 3.197
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 1.154
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1179 whale

Coin: [[whale-744193ce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/76=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $34,650 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/76=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.823%, max drawdown 0.0%, 30m change 3.197%, first touch neither, hypothetical exit TIME_30M 1.154% → WIN
