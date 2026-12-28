---
near_miss: "NM-2781"
symbol: "Ratbrain"
contract: "0xdaB29f30fd6b466657015D7e9DC8F36E68B170B3"
detected_at: "2026-12-20T12:49:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/59=1.12 (need >=2)"
margin_diff: -0.881
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.223
max_drawdown_pct: 0.0
chg_30m_pct: 33.223
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.585
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2781 Ratbrain

Coin: [[Ratbrain-dab270b3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/59=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,612 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/59=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.223%, max drawdown 0.0%, 30m change 33.223%, first touch TP, hypothetical exit TP 30.585% → WIN
