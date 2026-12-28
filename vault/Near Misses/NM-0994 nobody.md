---
near_miss: "NM-0994"
symbol: "nobody"
contract: "0x9dCB112b08F4Fdf4115a241DBb268f306ed73e5A"
detected_at: "2026-12-16T02:54:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/64=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.698
max_drawdown_pct: -3.268
chg_30m_pct: -2.905
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.828
hypothetical_outcome: "LOSS"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0994 nobody

Coin: [[nobody-9dcb3e5a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/64=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,011 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/64=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.698%, max drawdown -3.268%, 30m change -2.905%, first touch neither, hypothetical exit F6_TIME -4.828% → LOSS
