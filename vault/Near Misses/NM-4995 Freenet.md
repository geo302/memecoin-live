---
near_miss: "NM-4995"
symbol: "Freenet"
contract: "0x56188A14c1671532D6E2f621C3e287D84036dBBB"
detected_at: "2026-12-26T04:02:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/48=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.331
max_drawdown_pct: 0.0
chg_30m_pct: 32.331
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.71
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4995 Freenet

Coin: [[Freenet-5618dbbb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/48=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $41,969 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/48=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.331%, max drawdown 0.0%, 30m change 32.331%, first touch TP, hypothetical exit TP 29.71% → WIN
