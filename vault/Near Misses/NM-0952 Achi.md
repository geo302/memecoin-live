---
near_miss: "NM-0952"
symbol: "Achi"
contract: "0x9fdf8aB181539c6a7746c31FEe1c52CE1857F39d"
detected_at: "2026-12-16T00:03:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/79=1.01 (need >=2)"
margin_diff: -0.987
margin_diff_pct: -49.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.046
max_drawdown_pct: 0.0
chg_30m_pct: 4.046
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.986
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0952 Achi

Coin: [[Achi-9fdff39d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/79=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $32,067 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/79=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.046%, max drawdown 0.0%, 30m change 4.046%, first touch neither, hypothetical exit F6_TIME 1.986% → WIN
