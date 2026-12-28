---
near_miss: "NM-1623"
symbol: "Capinu"
contract: "0xbDCcE9E5f79670e9B3c85d073Ee69Bd4FD68e8D0"
detected_at: "2026-12-17T23:30:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/66=1.11 (need >=2)"
margin_diff: -0.894
margin_diff_pct: -44.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.312
max_drawdown_pct: 0.0
chg_30m_pct: 18.494
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.514
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1623 Capinu

Coin: [[Capinu-bdcce8d0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/66=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $33,953 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/66=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.312%, max drawdown 0.0%, 30m change 18.494%, first touch TP, hypothetical exit TP 38.514% → WIN
