---
near_miss: "NM-4089"
symbol: "LEAR"
contract: "0x8Dd8117F632C050dAF5a7BD8b8bE335aA85e392f"
detected_at: "2026-12-23T23:33:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/47=1.32 (need >=2)"
margin_diff: -0.681
margin_diff_pct: -34.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.995
max_drawdown_pct: -8.623
chg_30m_pct: 47.995
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.094
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4089 LEAR

Coin: [[LEAR-8dd8392f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/47=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,127 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/47=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.995%, max drawdown -8.623%, 30m change 47.995%, first touch TP, hypothetical exit TP 28.094% → WIN
