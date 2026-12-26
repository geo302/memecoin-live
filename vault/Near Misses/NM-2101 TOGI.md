---
near_miss: "NM-2101"
symbol: "TOGI"
contract: "0x1E82F2B342A1B8F944c57b1235cfec1eDaD149FC"
detected_at: "2026-12-19T02:40:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/72=1.14 (need >=2)"
margin_diff: -0.861
margin_diff_pct: -43.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.35
max_drawdown_pct: -4.759
chg_30m_pct: 23.35
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.908
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2101 TOGI

Coin: [[TOGI-1e8249fc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/72=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $38,588 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/72=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.35%, max drawdown -4.759%, 30m change 23.35%, first touch TP, hypothetical exit TP 20.908% → WIN
