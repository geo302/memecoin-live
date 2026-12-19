---
near_miss: "NM-1424"
symbol: "George"
contract: "0x5e6Ce3f8A5634592B355979d35A930847631c922"
detected_at: "2026-12-17T11:00:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/84=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.679
max_drawdown_pct: 0.0
chg_30m_pct: 23.679
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.23
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1424 George

Coin: [[George-5e6cc922]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/84=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $37,677 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/84=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.679%, max drawdown 0.0%, 30m change 23.679%, first touch TP, hypothetical exit TP 21.23% → WIN
