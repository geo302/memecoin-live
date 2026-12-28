---
near_miss: "NM-0659"
symbol: "BROK"
contract: "0xd801a1BDd4cc7f7D299AC080f6625E781a602340"
detected_at: "2026-12-13T21:22:42-05:00"
failed_check: "F1"
failed_detail: "5m +5.47% (need +50..+300), 1h +4959% (need <= +3500)"
margin_diff: -44.53
margin_diff_pct: -89.06
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.913
max_drawdown_pct: -9.123
chg_30m_pct: 5.987
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.439
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0659 BROK

Coin: [[BROK-d8012340]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +5.47% (need +50..+300), 1h +4959% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +5.47% (need +50..+300), 1h +4959% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 10.93 (need >=0.82)
- [[Rule F3]] PASS: liq $59,602 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 1672/830=2.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/?%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 24.913%, max drawdown -9.123%, 30m change 5.987%, first touch TP, hypothetical exit TP 22.439% → WIN
