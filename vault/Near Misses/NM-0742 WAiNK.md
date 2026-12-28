---
near_miss: "NM-0742"
symbol: "WAiNK"
contract: "0x8Aa1e064192E2a42D714cAc24E594a39F07B1475"
detected_at: "2026-12-15T06:40:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/72=1.26 (need >=2)"
margin_diff: -0.736
margin_diff_pct: -36.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.379
max_drawdown_pct: 0.0
chg_30m_pct: 15.379
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.094
hypothetical_outcome: "WIN"
smart_wallet_count: 42
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0742 WAiNK

Coin: [[WAiNK-8aa11475]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/72=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $34,491 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/72=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.379%, max drawdown 0.0%, 30m change 15.379%, first touch neither, hypothetical exit TIME_30M 13.094% → WIN
