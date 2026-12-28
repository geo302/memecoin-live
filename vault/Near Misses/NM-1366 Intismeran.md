---
near_miss: "NM-1366"
symbol: "Intismeran"
contract: "0x04E358C65A729d6fdc45c8c6961Ef156598C2717"
detected_at: "2026-12-17T07:26:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/70=1.23 (need >=2)"
margin_diff: -0.771
margin_diff_pct: -38.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.544
max_drawdown_pct: 0.0
chg_30m_pct: 15.544
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.256
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1366 Intismeran

Coin: [[Intismeran-04e32717]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/70=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,568 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/70=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.544%, max drawdown 0.0%, 30m change 15.544%, first touch neither, hypothetical exit TIME_30M 13.256% → WIN
