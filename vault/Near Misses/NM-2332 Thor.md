---
near_miss: "NM-2332"
symbol: "Thor"
contract: "0xD1c5c29E719e114C5D9922d5C3bCbB4CCd804EFa"
detected_at: "2026-12-19T13:40:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/63=1.10 (need >=2)"
margin_diff: -0.905
margin_diff_pct: -45.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.622
max_drawdown_pct: 0.0
chg_30m_pct: 44.622
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.752
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2332 Thor

Coin: [[Thor-d1c54efa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/63=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,542 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/63=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.622%, max drawdown 0.0%, 30m change 44.622%, first touch TP, hypothetical exit TP 24.752% → WIN
