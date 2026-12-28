---
near_miss: "NM-3199"
symbol: "SOLC"
contract: "0x37C4cD3EC430dDC102A1914b86b62bf223B1d7fC"
detected_at: "2026-12-21T15:51:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/58=1.28 (need >=2)"
margin_diff: -0.724
margin_diff_pct: -36.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.043
max_drawdown_pct: 0.0
chg_30m_pct: 12.043
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.824
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3199 SOLC

Coin: [[SOLC-37c4d7fc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/58=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $38,360 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/58=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.043%, max drawdown 0.0%, 30m change 12.043%, first touch neither, hypothetical exit TIME_30M 9.824% → WIN
