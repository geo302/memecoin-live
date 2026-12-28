---
near_miss: "NM-4962"
symbol: "NEWEDEN"
contract: "0x6fA183117120215a3d515eec36aBd91D18a3Ab8d"
detected_at: "2026-12-26T01:57:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.351
margin_diff_pct: -42.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 166.267
max_drawdown_pct: 0.0
chg_30m_pct: 166.267
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.727
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4962 NEWEDEN

Coin: [[NEWEDEN-6fa1ab8d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +734% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $37,216 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/13=3.77 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 166.267%, max drawdown 0.0%, 30m change 166.267%, first touch TP, hypothetical exit TP 23.727% → WIN
