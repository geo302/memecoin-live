---
near_miss: "NM-1143"
symbol: "BEANIE"
contract: "0xBE4664924a2c0aaF2F33ddb53009e476a9943bFB"
detected_at: "2026-12-16T15:22:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/70=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.985
max_drawdown_pct: 0.0
chg_30m_pct: 19.985
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.609
hypothetical_outcome: "WIN"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1143 BEANIE

Coin: [[BEANIE-be463bfb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/70=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $33,145 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/70=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.985%, max drawdown 0.0%, 30m change 19.985%, first touch neither, hypothetical exit TIME_30M 17.609% → WIN
