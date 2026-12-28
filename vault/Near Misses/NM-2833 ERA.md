---
near_miss: "NM-2833"
symbol: "ERA"
contract: "0x6A9BF6C2D2C6EF743fC7329eA97856Dd78Bb0dF5"
detected_at: "2026-12-20T15:04:14-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.359
margin_diff_pct: -43.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 413.764
max_drawdown_pct: 0.0
chg_30m_pct: 362.896
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 58.527
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2833 ERA

Coin: [[ERA-6a9b0df5]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $30,044 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/22=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 413.764%, max drawdown 0.0%, 30m change 362.896%, first touch TP, hypothetical exit TP 58.527% → WIN
