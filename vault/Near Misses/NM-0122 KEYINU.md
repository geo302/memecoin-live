---
near_miss: "NM-0122"
symbol: "KEYINU"
contract: "0xc843ae7A510d980c0895375b915935159Af4f701"
detected_at: "2026-12-04T02:10:35-05:00"
failed_check: "F3"
failed_detail: "liq $19,278 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -10722
margin_diff_pct: -35.74
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 86.129
max_drawdown_pct: -16.456
chg_30m_pct: -1.264
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.653
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0122 KEYINU

Coin: [[KEYINU-c843f701]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,278 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +99.47% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,278 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 159/46=3.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 86.129%, max drawdown -16.456%, 30m change -1.264%, first touch TP, hypothetical exit TP 20.653% → WIN
