---
near_miss: "NM-1136"
symbol: "BEANIE"
contract: "0xB6774bFBe3881D19E07e9aD8Da0d1d7bf408E6da"
detected_at: "2026-12-16T14:56:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/61=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.126
max_drawdown_pct: -3.358
chg_30m_pct: 17.126
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.806
hypothetical_outcome: "WIN"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1136 BEANIE

Coin: [[BEANIE-b677e6da]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/61=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $34,764 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/61=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.126%, max drawdown -3.358%, 30m change 17.126%, first touch neither, hypothetical exit TIME_30M 14.806% → WIN
