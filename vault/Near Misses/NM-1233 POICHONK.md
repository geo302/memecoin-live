---
near_miss: "NM-1233"
symbol: "POICHONK"
contract: "0x62fD94Bf06dFC4De2c3bE3b91dbB5B792f854E1e"
detected_at: "2026-12-16T22:23:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/57=1.26 (need >=2)"
margin_diff: -0.737
margin_diff_pct: -36.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.933
max_drawdown_pct: 0.0
chg_30m_pct: 19.933
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.558
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1233 POICHONK

Coin: [[POICHONK-62fd4e1e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/57=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,324 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/57=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.933%, max drawdown 0.0%, 30m change 19.933%, first touch neither, hypothetical exit TIME_30M 17.558% → WIN
