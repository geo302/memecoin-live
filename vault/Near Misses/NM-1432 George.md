---
near_miss: "NM-1432"
symbol: "George"
contract: "0x7E6c7f6FA9863Da8bbaDDB84a1555a48bd4a5b60"
detected_at: "2026-12-17T11:39:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/75=1.05 (need >=2)"
margin_diff: -0.947
margin_diff_pct: -47.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.095
max_drawdown_pct: 0.0
chg_30m_pct: 28.488
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.519
hypothetical_outcome: "WIN"
smart_wallet_count: 9
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1432 George

Coin: [[George-7e6c5b60]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/75=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $34,767 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/75=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.095%, max drawdown 0.0%, 30m change 28.488%, first touch TP, hypothetical exit TP 27.519% → WIN
