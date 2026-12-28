---
near_miss: "NM-3181"
symbol: "SOLC"
contract: "0x85eb8679e3e2d13788BFF93De76411C694126E1B"
detected_at: "2026-12-21T14:30:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/75=1.07 (need >=2)"
margin_diff: -0.933
margin_diff_pct: -46.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.174
max_drawdown_pct: 0.0
chg_30m_pct: 16.174
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.873
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3181 SOLC

Coin: [[SOLC-85eb6e1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/75=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $36,750 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/75=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.174%, max drawdown 0.0%, 30m change 16.174%, first touch neither, hypothetical exit TIME_30M 13.873% → WIN
