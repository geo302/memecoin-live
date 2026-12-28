---
near_miss: "NM-3990"
symbol: "PLEDGY"
contract: "0xB9c6FfE48f66D68c549DbEf4c52bb83E69305107"
detected_at: "2026-12-23T17:25:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/65=1.35 (need >=2)"
margin_diff: -0.646
margin_diff_pct: -32.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.649
max_drawdown_pct: 0.0
chg_30m_pct: 9.649
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.478
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3990 PLEDGY

Coin: [[PLEDGY-b9c65107]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/65=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +258% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $43,412 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/65=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.649%, max drawdown 0.0%, 30m change 9.649%, first touch neither, hypothetical exit F6_TIME 7.478% → WIN
