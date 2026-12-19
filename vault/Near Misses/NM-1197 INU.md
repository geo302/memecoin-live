---
near_miss: "NM-1197"
symbol: "INU"
contract: "0x235E6306edfE7a86E51be18b6EE649458f1B7d9d"
detected_at: "2026-12-16T19:40:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/64=1.27 (need >=2)"
margin_diff: -0.734
margin_diff_pct: -36.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.22
max_drawdown_pct: 0.0
chg_30m_pct: 17.22
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.899
hypothetical_outcome: "WIN"
smart_wallet_count: 44
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1197 INU

Coin: [[INU-235e7d9d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/64=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $36,624 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/64=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.22%, max drawdown 0.0%, 30m change 17.22%, first touch neither, hypothetical exit TIME_30M 14.899% → WIN
