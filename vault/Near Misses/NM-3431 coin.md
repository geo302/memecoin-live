---
near_miss: "NM-3431"
symbol: "솔라나"
contract: "0xe8D10e996FF8859E3304cFd1aEe936B0165A9bc7"
detected_at: "2026-12-22T05:47:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/64=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.632
max_drawdown_pct: 0.0
chg_30m_pct: 18.632
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.283
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3431 coin

Coin: [[coin-e8d19bc7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/64=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +100% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $31,404 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/64=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.632%, max drawdown 0.0%, 30m change 18.632%, first touch neither, hypothetical exit TIME_30M 16.283% → WIN
