---
near_miss: "NM-1087"
symbol: "JUMBO"
contract: "0x37BBf49EF5932D2664Bc75715E04EFe82e18791D"
detected_at: "2026-12-16T11:14:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/68=1.10 (need >=2)"
margin_diff: -0.897
margin_diff_pct: -44.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.194
max_drawdown_pct: -5.856
chg_30m_pct: 3.194
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.15
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1087 JUMBO

Coin: [[JUMBO-37bb791d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/68=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $32,271 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/68=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.194%, max drawdown -5.856%, 30m change 3.194%, first touch neither, hypothetical exit F6_TIME 1.15% → WIN
