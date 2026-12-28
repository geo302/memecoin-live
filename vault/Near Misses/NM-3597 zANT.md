---
near_miss: "NM-3597"
symbol: "zANT"
contract: "0x40D1E3bC9752ed323688Bbef635632b4b618de03"
detected_at: "2026-12-22T16:50:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/41=1.46 (need >=2)"
margin_diff: -0.537
margin_diff_pct: -26.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.478
max_drawdown_pct: -0.528
chg_30m_pct: 9.235
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.072
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3597 zANT

Coin: [[zANT-40d1de03]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/41=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $37,520 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/41=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.478%, max drawdown -0.528%, 30m change 9.235%, first touch neither, hypothetical exit TIME_30M 7.072% → WIN
