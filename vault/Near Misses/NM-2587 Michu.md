---
near_miss: "NM-2587"
symbol: "Michu"
contract: "0x8DAf526AafbD0b0E27277559E725e6ea2EB576aE"
detected_at: "2026-12-20T02:57:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/62=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.218
max_drawdown_pct: 0.0
chg_30m_pct: 8.218
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.075
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2587 Michu

Coin: [[Michu-8daf76ae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/62=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,301 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/62=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.218%, max drawdown 0.0%, 30m change 8.218%, first touch neither, hypothetical exit F6_TIME 6.075% → WIN
