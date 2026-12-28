---
near_miss: "NM-1151"
symbol: "BEANIE"
contract: "0x43eEf2e6804aEC621e0c69Cc8de616f90be8C28D"
detected_at: "2026-12-16T16:07:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/69=1.07 (need >=2)"
margin_diff: -0.928
margin_diff_pct: -46.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.307
max_drawdown_pct: 0.0
chg_30m_pct: 10.307
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.123
hypothetical_outcome: "WIN"
smart_wallet_count: 1
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1151 BEANIE

Coin: [[BEANIE-43eec28d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/69=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $32,160 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/69=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.307%, max drawdown 0.0%, 30m change 10.307%, first touch neither, hypothetical exit F6_TIME 8.123% → WIN
