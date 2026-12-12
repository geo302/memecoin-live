---
near_miss: "NM-0250"
symbol: "DCTY"
contract: "0x254A589698CdAc4FCe16648e7fD2466008acE777"
detected_at: "2026-12-08T01:04:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.196
margin_diff_pct: -23.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.824
chg_30m_pct: -0.912
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.874
hypothetical_outcome: "LOSS"
smart_wallet_count: 51
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0250 DCTY

Coin: [[DCTY-254ae777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,611 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/41=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.824%, 30m change -0.912%, first touch neither, hypothetical exit F6_TIME -2.874% → LOSS
