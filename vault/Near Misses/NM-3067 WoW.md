---
near_miss: "NM-3067"
symbol: "WoW"
contract: "0xC26dE5fFA5a57b3563e580ba4fA540F02A85aB34"
detected_at: "2026-12-21T07:10:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/81=1.10 (need >=2)"
margin_diff: -0.901
margin_diff_pct: -45.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.706
max_drawdown_pct: 0.0
chg_30m_pct: 20.706
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.315
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3067 WoW

Coin: [[WoW-c26dab34]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/81=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.34 (need >=0.82)
- [[Rule F3]] PASS: liq $34,234 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/81=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 20.706%, max drawdown 0.0%, 30m change 20.706%, first touch neither, hypothetical exit TIME_30M 18.315% → WIN
