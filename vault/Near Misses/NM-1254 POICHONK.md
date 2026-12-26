---
near_miss: "NM-1254"
symbol: "POICHONK"
contract: "0xc42ad6135F11963d5E1720a0aF5b54459746DC65"
detected_at: "2026-12-17T00:04:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/59=1.15 (need >=2)"
margin_diff: -0.847
margin_diff_pct: -42.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.91
max_drawdown_pct: -5.174
chg_30m_pct: 11.281
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.077
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1254 POICHONK

Coin: [[POICHONK-c42adc65]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/59=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $31,463 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/59=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.91%, max drawdown -5.174%, 30m change 11.281%, first touch neither, hypothetical exit TIME_30M 9.077% → WIN
