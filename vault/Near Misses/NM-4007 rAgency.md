---
near_miss: "NM-4007"
symbol: "rAgency"
contract: "0xdf43f7d029Fa133965667b3dC2a6fa26527A3C6e"
detected_at: "2026-12-23T18:23:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/61=1.07 (need >=2)"
margin_diff: -0.934
margin_diff_pct: -46.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.502
max_drawdown_pct: 0.0
chg_30m_pct: 21.573
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.938
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4007 rAgency

Coin: [[rAgency-df433c6e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/61=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,600 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/61=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.502%, max drawdown 0.0%, 30m change 21.573%, first touch TP, hypothetical exit TP 26.938% → WIN
