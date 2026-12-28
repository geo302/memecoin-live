---
near_miss: "NM-3602"
symbol: "zANT"
contract: "0x0864B67570a3e4E239353e5eBe07603ce05ED72a"
detected_at: "2026-12-22T16:59:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/54=1.31 (need >=2)"
margin_diff: -0.685
margin_diff_pct: -34.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.34
max_drawdown_pct: -0.967
chg_30m_pct: 8.703
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 6.551
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3602 zANT

Coin: [[zANT-0864d72a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/54=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $40,466 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/54=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.34%, max drawdown -0.967%, 30m change 8.703%, first touch neither, hypothetical exit TIME_30M 6.551% → WIN
