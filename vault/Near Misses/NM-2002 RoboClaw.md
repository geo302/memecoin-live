---
near_miss: "NM-2002"
symbol: "RoboClaw"
contract: "0xc95C2FFAb55C06727437d80640859Fa284432ba3"
detected_at: "2026-12-18T21:54:35-05:00"
failed_check: "F7"
failed_detail: "F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]"
margin_diff: null
margin_diff_pct: null
f7_status: "FAIL"
tracking_status: "done"
max_gain_pct: 210.231
max_drawdown_pct: 0.0
chg_30m_pct: 105.331
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.519
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F7", "win"]
---
# Near miss NM-2002 RoboClaw

Coin: [[RoboClaw-c95c2ba3]]  ·  Failed only: [[Rule F7]]  ·  [[Near Misses]]

Never traded. Failed **F7**: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +343% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $50,148 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 132/52=2.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] FAIL: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]

## 30-minute tracking
status done, max gain 210.231%, max drawdown 0.0%, 30m change 105.331%, first touch TP, hypothetical exit TP 25.519% → WIN
