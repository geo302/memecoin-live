---
near_miss: "NM-4418"
symbol: "JellyJelly"
contract: "0xd2402F1a5638AE34d4078fC2B04409d8eF2cF5Ae"
detected_at: "2026-12-24T17:53:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/63=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.242
max_drawdown_pct: 0.0
chg_30m_pct: 21.459
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.822
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4418 JellyJelly

Coin: [[JellyJelly-d240f5ae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/63=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $39,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/63=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.242%, max drawdown 0.0%, 30m change 21.459%, first touch TP, hypothetical exit TP 19.822% → WIN
