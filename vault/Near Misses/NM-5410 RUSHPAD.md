---
near_miss: "NM-5410"
symbol: "RUSHPAD"
contract: "0xA7C904d664deB4b57ECD877A43b67a9BD938c5a5"
detected_at: "2026-12-27T16:40:58-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.172
margin_diff_pct: -20.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.229
max_drawdown_pct: 0.0
chg_30m_pct: 62.61
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.706
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5410 RUSHPAD

Coin: [[RUSHPAD-a7c9c5a5]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $36,045 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 67/31=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 67.229%, max drawdown 0.0%, 30m change 62.61%, first touch TP, hypothetical exit TP 40.706% → WIN
