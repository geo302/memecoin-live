---
near_miss: "NM-1930"
symbol: "PINATA"
contract: "0x784aD6D3479252FB810405029a2654d8a16Fda52"
detected_at: "2026-12-18T18:03:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/57=1.49 (need >=2)"
margin_diff: -0.509
margin_diff_pct: -25.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.476
max_drawdown_pct: 0.0
chg_30m_pct: 3.119
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.077
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1930 PINATA

Coin: [[PINATA-784ada52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/57=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +599% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] PASS: liq $26,141 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/57=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.476%, max drawdown 0.0%, 30m change 3.119%, first touch neither, hypothetical exit F6_TIME 1.077% → WIN
