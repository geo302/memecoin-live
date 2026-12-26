---
near_miss: "NM-2291"
symbol: "Banthropic"
contract: "0x40e232C48daE419C060eE329207108e6068624Ed"
detected_at: "2026-12-19T11:10:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/75=1.19 (need >=2)"
margin_diff: -0.813
margin_diff_pct: -40.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.945
max_drawdown_pct: 0.0
chg_30m_pct: 1.945
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.074
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2291 Banthropic

Coin: [[Banthropic-40e224ed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/75=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $40,069 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/75=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.945%, max drawdown 0.0%, 30m change 1.945%, first touch neither, hypothetical exit F6_TIME -0.074% → LOSS
