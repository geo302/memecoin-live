---
near_miss: "NM-2159"
symbol: "FINNBAGS"
contract: "0x83B28D104c19189545464ba5F71686a267d733C9"
detected_at: "2026-12-19T05:20:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/66=1.24 (need >=2)"
margin_diff: -0.758
margin_diff_pct: -37.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.889
max_drawdown_pct: 0.0
chg_30m_pct: 14.235
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.973
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2159 FINNBAGS

Coin: [[FINNBAGS-83b233c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/66=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,944 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/66=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.889%, max drawdown 0.0%, 30m change 14.235%, first touch neither, hypothetical exit TIME_30M 11.973% → WIN
