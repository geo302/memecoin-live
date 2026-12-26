---
near_miss: "NM-1799"
symbol: "CHEPE"
contract: "0x884e4337dBA84328ec70f3788566D469D23FEA1D"
detected_at: "2026-12-18T11:44:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/70=1.11 (need >=2)"
margin_diff: -0.886
margin_diff_pct: -44.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.231
max_drawdown_pct: 0.0
chg_30m_pct: 14.338
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.074
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1799 CHEPE

Coin: [[CHEPE-884eea1d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/70=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,579 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/70=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.231%, max drawdown 0.0%, 30m change 14.338%, first touch neither, hypothetical exit TIME_30M 12.074% → WIN
