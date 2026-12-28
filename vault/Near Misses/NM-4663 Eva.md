---
near_miss: "NM-4663"
symbol: "Eva"
contract: "0x777C8C213f5BC949b9Ab973AE8b9d2eE1755388c"
detected_at: "2026-12-25T08:25:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/63=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.021
max_drawdown_pct: -5.992
chg_30m_pct: 34.021
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.419
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4663 Eva

Coin: [[Eva-777c388c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/63=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $38,474 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/63=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.021%, max drawdown -5.992%, 30m change 34.021%, first touch TP, hypothetical exit TP 24.419% → WIN
