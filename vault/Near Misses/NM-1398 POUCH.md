---
near_miss: "NM-1398"
symbol: "POUCH"
contract: "0x2a3E440C457526Ce396C3c80B18c06D8437E310f"
detected_at: "2026-12-17T09:12:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/83=1.08 (need >=2)"
margin_diff: -0.916
margin_diff_pct: -45.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.734
chg_30m_pct: -0.983
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.943
hypothetical_outcome: "LOSS"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1398 POUCH

Coin: [[POUCH-2a3e310f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/83=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $38,829 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/83=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.734%, 30m change -0.983%, first touch neither, hypothetical exit F6_TIME -2.943% → LOSS
