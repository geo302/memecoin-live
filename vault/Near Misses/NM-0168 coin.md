---
near_miss: "NM-0168"
symbol: "クマ"
contract: "0x1034cDAa3bee59103bdF105e7676Fa5Ca0cd6777"
detected_at: "2026-12-06T05:15:26-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.172
margin_diff_pct: -20.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.165
max_drawdown_pct: 0.0
chg_30m_pct: 1.165
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.838
hypothetical_outcome: "LOSS"
smart_wallet_count: 51
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0168 coin

Coin: [[coin-10346777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +54.95% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $20,222 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/45=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.165%, max drawdown 0.0%, 30m change 1.165%, first touch neither, hypothetical exit F6_TIME -0.838% → LOSS
