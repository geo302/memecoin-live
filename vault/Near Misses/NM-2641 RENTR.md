---
near_miss: "NM-2641"
symbol: "RENTR"
contract: "0x0Bb9453fB36a30FA955CDE2Ef15DD766f5897d27"
detected_at: "2026-12-20T05:54:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 127/99=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.788
max_drawdown_pct: 0.0
chg_30m_pct: 14.788
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.515
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2641 RENTR

Coin: [[RENTR-0bb97d27]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 127/99=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +822% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.90 (need >=0.82)
- [[Rule F3]] PASS: liq $30,580 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 127/99=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.788%, max drawdown 0.0%, 30m change 14.788%, first touch neither, hypothetical exit TIME_30M 12.515% → WIN
