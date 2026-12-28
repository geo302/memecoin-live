---
near_miss: "NM-4106"
symbol: "LEAR"
contract: "0x4b93CaC8c60E6d2B4cD4E80F13B3ffeB627B3148"
detected_at: "2026-12-24T00:25:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/52=1.21 (need >=2)"
margin_diff: -0.788
margin_diff_pct: -39.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.415
max_drawdown_pct: 0.0
chg_30m_pct: 41.234
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.278
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4106 LEAR

Coin: [[LEAR-4b933148]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/52=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,309 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/52=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 58.415%, max drawdown 0.0%, 30m change 41.234%, first touch TP, hypothetical exit TP 55.278% → WIN
