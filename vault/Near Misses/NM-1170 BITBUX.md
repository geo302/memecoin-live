---
near_miss: "NM-1170"
symbol: "BITBUX"
contract: "0xF7fddb19543bB749bCDd076CA3b6460CE5532935"
detected_at: "2026-12-16T17:45:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/71=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.241
max_drawdown_pct: -7.591
chg_30m_pct: 11.241
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.038
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1170 BITBUX

Coin: [[BITBUX-f7fd2935]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/71=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $33,461 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/71=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.241%, max drawdown -7.591%, 30m change 11.241%, first touch neither, hypothetical exit TIME_30M 9.038% → WIN
