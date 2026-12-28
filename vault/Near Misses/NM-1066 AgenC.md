---
near_miss: "NM-1066"
symbol: "AgenC"
contract: "0x0b4F887c79B553184C28DF05398356221Da6dd37"
detected_at: "2026-12-16T09:13:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/62=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.637
max_drawdown_pct: 0.0
chg_30m_pct: 13.984
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.149
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1066 AgenC

Coin: [[AgenC-0b4fdd37]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/62=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $33,601 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/62=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.637%, max drawdown 0.0%, 30m change 13.984%, first touch TP, hypothetical exit TP 23.149% → WIN
