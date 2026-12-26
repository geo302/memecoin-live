---
near_miss: "NM-2353"
symbol: "BarkLM"
contract: "0x7Fa7dE85f212a3249aa290aE3EbAA07f93761CCa"
detected_at: "2026-12-19T14:41:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/82=1.02 (need >=2)"
margin_diff: -0.976
margin_diff_pct: -48.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.511
max_drawdown_pct: 0.0
chg_30m_pct: 6.511
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.401
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2353 BarkLM

Coin: [[BarkLM-7fa71cca]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/82=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $40,383 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/82=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.511%, max drawdown 0.0%, 30m change 6.511%, first touch neither, hypothetical exit F6_TIME 4.401% → WIN
