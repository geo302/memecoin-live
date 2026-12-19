---
near_miss: "NM-1946"
symbol: "Shao"
contract: "0x0e751D51a5E56A39448Ac058c873182E53A7dEFd"
detected_at: "2026-12-18T19:00:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/57=1.19 (need >=2)"
margin_diff: -0.807
margin_diff_pct: -40.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.483
max_drawdown_pct: -1.22
chg_30m_pct: -1.22
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.176
hypothetical_outcome: "LOSS"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1946 Shao

Coin: [[Shao-0e75defd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/57=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $40,563 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/57=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.483%, max drawdown -1.22%, 30m change -1.22%, first touch neither, hypothetical exit F6_TIME -3.176% → LOSS
