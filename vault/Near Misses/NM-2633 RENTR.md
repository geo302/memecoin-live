---
near_miss: "NM-2633"
symbol: "RENTR"
contract: "0x02f90DCc4E7e82cf554a01F95e29dD864d0285D0"
detected_at: "2026-12-20T05:30:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/68=1.16 (need >=2)"
margin_diff: -0.838
margin_diff_pct: -41.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.423
max_drawdown_pct: 0.0
chg_30m_pct: 54.423
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.685
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2633 RENTR

Coin: [[RENTR-02f985d0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/68=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $35,295 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/68=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.423%, max drawdown 0.0%, 30m change 54.423%, first touch TP, hypothetical exit TP 34.685% → WIN
