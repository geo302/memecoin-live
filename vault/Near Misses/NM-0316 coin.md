---
near_miss: "NM-0316"
symbol: "土狗"
contract: "0xd195a9E3ed5fd034b049e932F28df579ea0aA777"
detected_at: "2026-12-09T07:52:43-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.169
margin_diff_pct: -20.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.618
max_drawdown_pct: -1.329
chg_30m_pct: 21.618
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.21
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0316 coin

Coin: [[coin-d195a777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $20,061 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 85/40=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.618%, max drawdown -1.329%, 30m change 21.618%, first touch TP, hypothetical exit TP 19.21% → WIN
