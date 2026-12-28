---
near_miss: "NM-1524"
symbol: "KATAKANA"
contract: "0x09b80D94ddd29C02cdfAA8c712cc81f0D4BDA9A3"
detected_at: "2026-12-17T16:44:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/72=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.474
max_drawdown_pct: 0.0
chg_30m_pct: 25.474
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.935
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1524 KATAKANA

Coin: [[KATAKANA-09b8a9a3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/72=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,359 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/72=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.474%, max drawdown 0.0%, 30m change 25.474%, first touch TP, hypothetical exit TP 19.935% → WIN
