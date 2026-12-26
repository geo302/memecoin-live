---
near_miss: "NM-3117"
symbol: "PSC"
contract: "0x6627C05cc089E974fdBa5F585940D339C2665069"
detected_at: "2026-12-21T10:30:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/66=1.21 (need >=2)"
margin_diff: -0.788
margin_diff_pct: -39.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.516
max_drawdown_pct: 0.0
chg_30m_pct: 42.516
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.694
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3117 PSC

Coin: [[PSC-66275069]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/66=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,604 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/66=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.516%, max drawdown 0.0%, 30m change 42.516%, first touch TP, hypothetical exit TP 39.694% → WIN
