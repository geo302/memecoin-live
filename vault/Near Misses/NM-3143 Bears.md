---
near_miss: "NM-3143"
symbol: "Bears"
contract: "0xED8dD3b6Ad0987a50317dCE9C2AAa130F7d310e2"
detected_at: "2026-12-21T12:09:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 108/95=1.14 (need >=2)"
margin_diff: -0.863
margin_diff_pct: -43.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.581
max_drawdown_pct: 0.0
chg_30m_pct: 40.581
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.797
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3143 Bears

Coin: [[Bears-ed8d10e2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 108/95=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,344 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 108/95=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.581%, max drawdown 0.0%, 30m change 40.581%, first touch TP, hypothetical exit TP 37.797% → WIN
