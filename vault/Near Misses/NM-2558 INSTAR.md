---
near_miss: "NM-2558"
symbol: "INSTAR"
contract: "0x9a1FbCdd554Dfa020602BF5c7F4fC5190eDC11a5"
detected_at: "2026-12-20T01:29:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/62=1.21 (need >=2)"
margin_diff: -0.79
margin_diff_pct: -39.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.453
max_drawdown_pct: -1.012
chg_30m_pct: 23.453
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.009
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2558 INSTAR

Coin: [[INSTAR-9a1f11a5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/62=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,762 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/62=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.453%, max drawdown -1.012%, 30m change 23.453%, first touch TP, hypothetical exit TP 21.009% → WIN
