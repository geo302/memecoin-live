---
near_miss: "NM-1639"
symbol: "SKYCRAFT"
contract: "0x33012795Dd997E6578F01874Ea4AF291E4D0CF19"
detected_at: "2026-12-18T00:50:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/76=1.18 (need >=2)"
margin_diff: -0.816
margin_diff_pct: -40.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.673
max_drawdown_pct: 0.0
chg_30m_pct: 15.673
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.383
hypothetical_outcome: "WIN"
smart_wallet_count: 6
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1639 SKYCRAFT

Coin: [[SKYCRAFT-3301cf19]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/76=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +237% (need +50..+300), 1h +237% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,543 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/76=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.673%, max drawdown 0.0%, 30m change 15.673%, first touch neither, hypothetical exit TIME_30M 13.383% → WIN
