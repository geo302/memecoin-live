---
near_miss: "NM-2126"
symbol: "coal"
contract: "0x63D0D29AAC2F8daC6aAB5EFBa279e9F59D0B0462"
detected_at: "2026-12-19T03:50:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/74=1.04 (need >=2)"
margin_diff: -0.959
margin_diff_pct: -47.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.661
max_drawdown_pct: -3.448
chg_30m_pct: 19.661
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.292
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2126 coal

Coin: [[coal-63d00462]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/74=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,631 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/74=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.661%, max drawdown -3.448%, 30m change 19.661%, first touch neither, hypothetical exit TIME_30M 17.292% → WIN
