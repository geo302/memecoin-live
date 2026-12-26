---
near_miss: "NM-2179"
symbol: "WHOSRIGHT"
contract: "0x20DbfE5A38BFfd6fDD83fA352Ee514F420Eb8aCc"
detected_at: "2026-12-19T06:15:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 125/79=1.58 (need >=2)"
margin_diff: -0.418
margin_diff_pct: -20.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.554
max_drawdown_pct: 0.0
chg_30m_pct: 2.554
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.523
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2179 WHOSRIGHT

Coin: [[WHOSRIGHT-20db8acc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 125/79=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +989% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.67 (need >=0.82)
- [[Rule F3]] PASS: liq $33,613 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 125/79=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 2.554%, max drawdown 0.0%, 30m change 2.554%, first touch neither, hypothetical exit F6_TIME 0.523% → WIN
