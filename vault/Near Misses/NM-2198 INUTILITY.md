---
near_miss: "NM-2198"
symbol: "INUTILITY"
contract: "0x905dF45F4d632a2280556D8508DCbFE00a248f38"
detected_at: "2026-12-19T07:08:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/57=1.68 (need >=2)"
margin_diff: -0.316
margin_diff_pct: -15.8
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: null
hypothetical_pnl_pct: null
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2198 INUTILITY

Coin: [[INUTILITY-905d8f38]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/57=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +831% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.57 (need >=0.82)
- [[Rule F3]] PASS: liq $30,990 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/57=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 0.0%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit None None% → tracking
