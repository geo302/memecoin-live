---
near_miss: "NM-1616"
symbol: "SINGULARIT"
contract: "0x4a72bEad3c166C5e8782a128b637C81000804a46"
detected_at: "2026-12-17T23:00:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/75=1.01 (need >=2)"
margin_diff: -0.987
margin_diff_pct: -49.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.109
max_drawdown_pct: 0.0
chg_30m_pct: 14.109
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.849
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1616 SINGULARIT

Coin: [[SINGULARIT-4a724a46]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/75=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $35,333 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/75=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.109%, max drawdown 0.0%, 30m change 14.109%, first touch neither, hypothetical exit TIME_30M 11.849% → WIN
