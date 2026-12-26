---
near_miss: "NM-0465"
symbol: "ANT"
contract: "0x17cC980f50d5aDbA4b7FD01E4F67B88bc5DfD512"
detected_at: "2026-12-12T10:46:00-05:00"
failed_check: "F1"
failed_detail: "5m +367% (need +50..+300), 1h +367% (need <= +3500)"
margin_diff: 67.0
margin_diff_pct: 22.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.468
max_drawdown_pct: 0.0
chg_30m_pct: 28.268
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.039
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0465 ANT

Coin: [[ANT-17ccd512]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +367% (need +50..+300), 1h +367% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +367% (need +50..+300), 1h +367% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $20,673 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/28=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.468%, max drawdown 0.0%, 30m change 28.268%, first touch TP, hypothetical exit TP 25.039% → WIN
