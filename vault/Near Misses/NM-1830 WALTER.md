---
near_miss: "NM-1830"
symbol: "WALTER"
contract: "0x28dA9B08004defbbf4a5B11Cfc52F04E0AF967D6"
detected_at: "2026-12-18T13:10:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/71=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.716
max_drawdown_pct: 0.0
chg_30m_pct: 19.716
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.345
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1830 WALTER

Coin: [[WALTER-28da67d6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/71=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $37,352 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/71=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.716%, max drawdown 0.0%, 30m change 19.716%, first touch neither, hypothetical exit TIME_30M 17.345% → WIN
