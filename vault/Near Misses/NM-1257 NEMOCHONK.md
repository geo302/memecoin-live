---
near_miss: "NM-1257"
symbol: "NEMOCHONK"
contract: "0xcC7f4910d9c9f55f6D4191adB512EDF639f8ecd2"
detected_at: "2026-12-17T00:22:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/65=1.05 (need >=2)"
margin_diff: -0.954
margin_diff_pct: -47.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.681
max_drawdown_pct: 0.0
chg_30m_pct: 15.06
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.781
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1257 NEMOCHONK

Coin: [[NEMOCHONK-cc7fecd2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/65=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $32,497 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/65=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.681%, max drawdown 0.0%, 30m change 15.06%, first touch neither, hypothetical exit TIME_30M 12.781% → WIN
