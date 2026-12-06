---
near_miss: "NM-0148"
symbol: "HOPE"
contract: "0xb8944F95aB41c51a92021B1FC0254eB4F372ABCf"
detected_at: "2026-12-05T13:30:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 282/168=1.68 (need >=2)"
margin_diff: -0.321
margin_diff_pct: -16.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.74
max_drawdown_pct: -17.684
chg_30m_pct: -15.912
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.314
hypothetical_outcome: "LOSS"
smart_wallet_count: 79
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0148 HOPE

Coin: [[HOPE-b894abcf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 282/168=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.06% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 4.23 (need >=0.82)
- [[Rule F3]] PASS: liq $31,173 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 282/168=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 45.74%, max drawdown -17.684%, 30m change -15.912%, first touch SL, hypothetical exit STOP -19.314% → LOSS
