---
near_miss: "NM-2996"
symbol: "Elf"
contract: "0xe7047263d04D9054eEC51268B4a1eCb1B6D054e1"
detected_at: "2026-12-21T01:23:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/70=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.201
max_drawdown_pct: -7.047
chg_30m_pct: 5.201
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.118
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2996 Elf

Coin: [[Elf-e70454e1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/70=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,450 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/70=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.201%, max drawdown -7.047%, 30m change 5.201%, first touch neither, hypothetical exit F6_TIME 3.118% → WIN
