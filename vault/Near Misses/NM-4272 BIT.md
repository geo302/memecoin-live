---
near_miss: "NM-4272"
symbol: "BIT"
contract: "0x6d691Ebbc7F9E5e05AD345900350D59EDAb49b10"
detected_at: "2026-12-24T09:10:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/53=1.30 (need >=2)"
margin_diff: -0.698
margin_diff_pct: -34.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.056
max_drawdown_pct: -0.107
chg_30m_pct: 14.056
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.797
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4272 BIT

Coin: [[BIT-6d699b10]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/53=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $41,875 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/53=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.056%, max drawdown -0.107%, 30m change 14.056%, first touch neither, hypothetical exit TIME_30M 11.797% → WIN
