---
near_miss: "NM-3148"
symbol: "Bears"
contract: "0xb25b8aE0353D3B1cAcb5393A8baa81B06c9bA818"
detected_at: "2026-12-21T12:24:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 162/150=1.08 (need >=2)"
margin_diff: -0.92
margin_diff_pct: -46.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.633
max_drawdown_pct: 0.0
chg_30m_pct: 11.633
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.422
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3148 Bears

Coin: [[Bears-b25ba818]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 162/150=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $42,244 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 162/150=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.633%, max drawdown 0.0%, 30m change 11.633%, first touch neither, hypothetical exit TIME_30M 9.422% → WIN
