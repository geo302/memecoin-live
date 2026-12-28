---
near_miss: "NM-2256"
symbol: "PQAI"
contract: "0x778cEAAd26a02910A24D1365fD902C894c7B8B31"
detected_at: "2026-12-19T09:36:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/80=1.55 (need >=2)"
margin_diff: -0.45
margin_diff_pct: -22.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.871
max_drawdown_pct: 0.0
chg_30m_pct: 2.05
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.03
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2256 PQAI

Coin: [[PQAI-778c8b31]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/80=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +279% (need +50..+300), 1h +935% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.81 (need >=0.82)
- [[Rule F3]] PASS: liq $32,660 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/80=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.871%, max drawdown 0.0%, 30m change 2.05%, first touch neither, hypothetical exit F6_TIME 0.03% → WIN
