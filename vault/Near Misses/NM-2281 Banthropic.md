---
near_miss: "NM-2281"
symbol: "Banthropic"
contract: "0x09471D4056dac6E60D111d913DF24b9cD879c129"
detected_at: "2026-12-19T10:44:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/72=1.24 (need >=2)"
margin_diff: -0.764
margin_diff_pct: -38.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.981
max_drawdown_pct: 0.0
chg_30m_pct: 11.981
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.764
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2281 Banthropic

Coin: [[Banthropic-0947c129]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/72=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $42,635 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/72=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.981%, max drawdown 0.0%, 30m change 11.981%, first touch neither, hypothetical exit TIME_30M 9.764% → WIN
