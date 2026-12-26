---
near_miss: "NM-3118"
symbol: "PSC"
contract: "0xf97741954D161208cDFA51A0B86B00C8dF182b12"
detected_at: "2026-12-21T10:34:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/72=1.31 (need >=2)"
margin_diff: -0.694
margin_diff_pct: -34.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.707
max_drawdown_pct: 0.0
chg_30m_pct: 34.707
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.312
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3118 PSC

Coin: [[PSC-f9772b12]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/72=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $37,727 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/72=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.707%, max drawdown 0.0%, 30m change 34.707%, first touch TP, hypothetical exit TP 19.312% → WIN
