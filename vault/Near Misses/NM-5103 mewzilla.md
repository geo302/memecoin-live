---
near_miss: "NM-5103"
symbol: "mewzilla"
contract: "0xE222B9F87fBA8142f1b80101f9fF90fE00c85D52"
detected_at: "2026-12-26T10:44:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/60=1.48 (need >=2)"
margin_diff: -0.517
margin_diff_pct: -25.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.963
max_drawdown_pct: -5.561
chg_30m_pct: 6.963
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.845
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5103 mewzilla

Coin: [[mewzilla-e2225d52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/60=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +262% (need +50..+300), 1h +262% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $45,016 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/60=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.963%, max drawdown -5.561%, 30m change 6.963%, first touch neither, hypothetical exit F6_TIME 4.845% → WIN
