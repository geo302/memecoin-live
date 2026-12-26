---
near_miss: "NM-2806"
symbol: "BREAD"
contract: "0xC1d7CA0aEc964ab6092A53b4a372Bcf2D78F4606"
detected_at: "2026-12-20T14:04:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 111/93=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.25
max_drawdown_pct: 0.0
chg_30m_pct: 12.25
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.027
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2806 BREAD

Coin: [[BREAD-c1d74606]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 111/93=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +235% (need +50..+300), 1h +235% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $42,683 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 111/93=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.25%, max drawdown 0.0%, 30m change 12.25%, first touch neither, hypothetical exit TIME_30M 10.027% → WIN
