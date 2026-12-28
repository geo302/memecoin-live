---
near_miss: "NM-4701"
symbol: "ARRAKEEN"
contract: "0x269008E849F82aA632E6a4CE79435B04a5FCAD69"
detected_at: "2026-12-25T10:59:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/66=1.14 (need >=2)"
margin_diff: -0.864
margin_diff_pct: -43.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.095
max_drawdown_pct: 0.0
chg_30m_pct: 15.225
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.943
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4701 ARRAKEEN

Coin: [[ARRAKEEN-2690ad69]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/66=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +258% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $44,737 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/66=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.095%, max drawdown 0.0%, 30m change 15.225%, first touch neither, hypothetical exit TIME_30M 12.943% → WIN
