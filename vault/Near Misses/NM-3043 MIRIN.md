---
near_miss: "NM-3043"
symbol: "MIRIN"
contract: "0x0fA1f4Fba66bE8172241281c85252dA40ad16630"
detected_at: "2026-12-21T05:41:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/82=1.10 (need >=2)"
margin_diff: -0.902
margin_diff_pct: -45.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.46
max_drawdown_pct: 0.0
chg_30m_pct: 11.46
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.253
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3043 MIRIN

Coin: [[MIRIN-0fa16630]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/82=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $38,159 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/82=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.46%, max drawdown 0.0%, 30m change 11.46%, first touch neither, hypothetical exit TIME_30M 9.253% → WIN
