---
near_miss: "NM-0648"
symbol: "cutecat"
contract: "0x2096f5F8f42eeB20911305f647ddBE0DeA97AcA0"
detected_at: "2026-12-13T14:48:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/46=1.70 (need >=2)"
margin_diff: -0.304
margin_diff_pct: -15.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.47
max_drawdown_pct: 0.0
chg_30m_pct: 0.47
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.52
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0648 cutecat

Coin: [[cutecat-2096aca0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/46=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +582% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] PASS: liq $25,091 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/46=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.47%, max drawdown 0.0%, 30m change 0.47%, first touch neither, hypothetical exit F6_TIME -1.52% → LOSS
