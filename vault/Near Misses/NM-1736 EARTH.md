---
near_miss: "NM-1736"
symbol: "EARTH"
contract: "0x791096324576b793554D09eEfA5087bcCc2befBa"
detected_at: "2026-12-18T08:00:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/91=1.07 (need >=2)"
margin_diff: -0.934
margin_diff_pct: -46.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.241
max_drawdown_pct: 0.0
chg_30m_pct: 13.241
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.998
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1736 EARTH

Coin: [[EARTH-7910efba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/91=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.27 (need >=0.82)
- [[Rule F3]] PASS: liq $34,336 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/91=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.241%, max drawdown 0.0%, 30m change 13.241%, first touch neither, hypothetical exit TIME_30M 10.998% → WIN
