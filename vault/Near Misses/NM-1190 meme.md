---
near_miss: "NM-1190"
symbol: "meme"
contract: "0xAF6B1974fb455DDe78f6D02c5cEA284CbeB4C468"
detected_at: "2026-12-16T19:00:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/72=1.10 (need >=2)"
margin_diff: -0.903
margin_diff_pct: -45.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.032
max_drawdown_pct: 0.0
chg_30m_pct: 18.032
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.694
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1190 meme

Coin: [[meme-af6bc468]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/72=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $32,991 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/72=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.032%, max drawdown 0.0%, 30m change 18.032%, first touch neither, hypothetical exit TIME_30M 15.694% → WIN
