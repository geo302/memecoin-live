---
near_miss: "NM-0073"
symbol: "EVAA"
contract: "0xE7A8f0Ef20036C4D60b8814771fa0c79C6487B07"
detected_at: "2026-11-29T20:08:40-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.44 (need >=0.82)"
margin_diff: -0.384
margin_diff_pct: -46.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 224.854
max_drawdown_pct: 0.0
chg_30m_pct: 114.883
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.75
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0073 EVAA

Coin: [[EVAA-e7a87b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.44 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +79.88% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.44 (need >=0.82)
- [[Rule F3]] PASS: liq $31,052 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/30=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 224.854%, max drawdown 0.0%, 30m change 114.883%, first touch TP, hypothetical exit TP 39.75% → WIN
