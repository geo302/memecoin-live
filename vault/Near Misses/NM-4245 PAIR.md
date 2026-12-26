---
near_miss: "NM-4245"
symbol: "PAIR"
contract: "0xf92b7D8254E6d646159d23fADf5F28bD1EE50CaB"
detected_at: "2026-12-24T07:53:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 56/46=1.22 (need >=2)"
margin_diff: -0.783
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.856
max_drawdown_pct: 0.0
chg_30m_pct: 36.253
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.51
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4245 PAIR

Coin: [[PAIR-f92b0cab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 56/46=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $37,250 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 56/46=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.856%, max drawdown 0.0%, 30m change 36.253%, first touch TP, hypothetical exit TP 21.51% → WIN
