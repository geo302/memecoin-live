---
near_miss: "NM-0281"
symbol: "Quant"
contract: "0x411602B20C06504A3a79f0B388794d573f2E0777"
detected_at: "2026-12-08T10:33:44-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.199
margin_diff_pct: -24.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.466
max_drawdown_pct: 0.0
chg_30m_pct: 2.466
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.437
hypothetical_outcome: "WIN"
smart_wallet_count: 51
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0281 Quant

Coin: [[Quant-41160777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,386 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 92/44=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.466%, max drawdown 0.0%, 30m change 2.466%, first touch neither, hypothetical exit F6_TIME 0.437% → WIN
