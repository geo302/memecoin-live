---
near_miss: "NM-2253"
symbol: "PQAI"
contract: "0xE1ed9950dfDBa6528AFE84240B393BA42762eC73"
detected_at: "2026-12-19T09:29:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/67=1.54 (need >=2)"
margin_diff: -0.463
margin_diff_pct: -23.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2253 PQAI

Coin: [[PQAI-e1edec73]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/67=1.54 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +1040% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.31 (need >=0.82)
- [[Rule F3]] PASS: liq $34,314 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/67=1.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
