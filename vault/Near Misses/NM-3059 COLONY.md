---
near_miss: "NM-3059"
symbol: "COLONY"
contract: "0xDDDeB728b3d5BB1D6C75Ee5fb48b6B0f79b339c9"
detected_at: "2026-12-21T06:40:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/72=1.10 (need >=2)"
margin_diff: -0.903
margin_diff_pct: -45.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.001
max_drawdown_pct: 0.0
chg_30m_pct: 18.001
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.665
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3059 COLONY

Coin: [[COLONY-ddde39c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/72=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $37,462 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/72=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.001%, max drawdown 0.0%, 30m change 18.001%, first touch neither, hypothetical exit TIME_30M 15.665% → WIN
