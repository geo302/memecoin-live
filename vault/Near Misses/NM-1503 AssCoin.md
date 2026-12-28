---
near_miss: "NM-1503"
symbol: "AssCoin"
contract: "0xe3C2C3Ad54Af3B7d8809d74bAb1e860CFf5d5D0D"
detected_at: "2026-12-17T15:43:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/86=1.05 (need >=2)"
margin_diff: -0.953
margin_diff_pct: -47.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.158
max_drawdown_pct: 0.0
chg_30m_pct: 18.638
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.719
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1503 AssCoin

Coin: [[AssCoin-e3c25d0d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/86=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $38,055 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/86=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.158%, max drawdown 0.0%, 30m change 18.638%, first touch TP, hypothetical exit TP 20.719% → WIN
