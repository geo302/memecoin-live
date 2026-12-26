---
near_miss: "NM-3416"
symbol: "RYOSHI"
contract: "0xf180fd19054e8Ca408F5456b07161e61EFa26F32"
detected_at: "2026-12-22T05:06:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/51=1.20 (need >=2)"
margin_diff: -0.804
margin_diff_pct: -40.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.739
max_drawdown_pct: 0.0
chg_30m_pct: 36.739
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.032
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3416 RYOSHI

Coin: [[RYOSHI-f1806f32]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/51=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $34,380 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/51=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.739%, max drawdown 0.0%, 30m change 36.739%, first touch TP, hypothetical exit TP 34.032% → WIN
