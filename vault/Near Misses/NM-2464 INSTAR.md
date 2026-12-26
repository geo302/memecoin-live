---
near_miss: "NM-2464"
symbol: "INSTAR"
contract: "0xBcA6cE54D5f0dB72f88aA03A1Db925a8666bdd43"
detected_at: "2026-12-19T20:24:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/67=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.627
max_drawdown_pct: 0.0
chg_30m_pct: 3.978
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.599
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2464 INSTAR

Coin: [[INSTAR-bca6dd43]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/67=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $39,185 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/67=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.627%, max drawdown 0.0%, 30m change 3.978%, first touch neither, hypothetical exit BREAKEVEN 0.599% → WIN
