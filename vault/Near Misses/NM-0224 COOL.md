---
near_miss: "NM-0224"
symbol: "COOL"
contract: "0x86b25114AfFFd34096762A9D47E1356334878777"
detected_at: "2026-12-07T20:34:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.158
margin_diff_pct: -19.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 52
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0224 COOL

Coin: [[COOL-86b28777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +62.35% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $21,679 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 99/44=2.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
