---
near_miss: "NM-0441"
symbol: "ENERGY"
contract: "0xDeA485055588dD525aBDe2Fd30Dbb463d87D8657"
detected_at: "2026-12-11T21:06:55-05:00"
failed_check: "F3"
failed_detail: "liq $16,617 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3383
margin_diff_pct: -16.91
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.275
max_drawdown_pct: -34.496
chg_30m_pct: 45.1
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.463
hypothetical_outcome: "WIN"
smart_wallet_count: 10
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0441 ENERGY

Coin: [[ENERGY-dea48657]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,617 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +81.54% (need +50..+300), 1h +3382% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.52 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,617 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 488/240=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 55.275%, max drawdown -34.496%, 30m change 45.1%, first touch TP, hypothetical exit TP 32.463% → WIN
