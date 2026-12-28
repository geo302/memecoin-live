---
near_miss: "NM-1669"
symbol: "PEERSWAP"
contract: "0xc0e5ffA4e135695a896bBFFF6534A71aef4EC8D9"
detected_at: "2026-12-18T03:04:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/76=1.07 (need >=2)"
margin_diff: -0.934
margin_diff_pct: -46.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.02
max_drawdown_pct: 0.0
chg_30m_pct: 10.02
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.841
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1669 PEERSWAP

Coin: [[PEERSWAP-c0e5c8d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/76=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $36,158 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/76=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.02%, max drawdown 0.0%, 30m change 10.02%, first touch neither, hypothetical exit F6_TIME 7.841% → WIN
