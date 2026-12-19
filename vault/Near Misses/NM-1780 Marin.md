---
near_miss: "NM-1780"
symbol: "Marin"
contract: "0xFd935bB50061959E27a1fD0b1585fEE1847c1207"
detected_at: "2026-12-18T10:34:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/83=1.05 (need >=2)"
margin_diff: -0.952
margin_diff_pct: -47.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.817
max_drawdown_pct: 0.0
chg_30m_pct: 5.817
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.722
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1780 Marin

Coin: [[Marin-fd931207]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/83=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $39,965 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/83=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.817%, max drawdown 0.0%, 30m change 5.817%, first touch neither, hypothetical exit F6_TIME 3.722% → WIN
