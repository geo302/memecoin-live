---
near_miss: "NM-3567"
symbol: "CACHE"
contract: "0x1dF5f1DB1284A5285378F161C222C72E5a2C3C5c"
detected_at: "2026-12-22T14:45:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/47=1.34 (need >=2)"
margin_diff: -0.66
margin_diff_pct: -33.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.077
max_drawdown_pct: 0.0
chg_30m_pct: 23.077
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.64
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3567 CACHE

Coin: [[CACHE-1df53c5c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/47=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,294 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/47=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.077%, max drawdown 0.0%, 30m change 23.077%, first touch TP, hypothetical exit TP 20.64% → WIN
