---
near_miss: "NM-3828"
symbol: "Life"
contract: "0x8c58c4322a6Dc512F5bABCf76B2B0Dd0988897B4"
detected_at: "2026-12-23T07:03:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/55=1.29 (need >=2)"
margin_diff: -0.709
margin_diff_pct: -35.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.981
max_drawdown_pct: 0.0
chg_30m_pct: 22.981
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.546
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3828 Life

Coin: [[Life-8c5897b4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/55=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,226 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/55=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.981%, max drawdown 0.0%, 30m change 22.981%, first touch TP, hypothetical exit TP 20.546% → WIN
