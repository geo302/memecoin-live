---
near_miss: "NM-2978"
symbol: "OFFICENOUN"
contract: "0x546a480c21599bb5FBA7B10225513340e12c0eaf"
detected_at: "2026-12-21T00:03:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/67=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.688
max_drawdown_pct: 0.0
chg_30m_pct: 16.688
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.378
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2978 OFFICENOUN

Coin: [[OFFICENOUN-546a0eaf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/67=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,325 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/67=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.688%, max drawdown 0.0%, 30m change 16.688%, first touch neither, hypothetical exit TIME_30M 14.378% → WIN
