---
near_miss: "NM-5147"
symbol: "BLASTED"
contract: "0xac4af74AFE7aCFE56E0991404090Ebd79159c24e"
detected_at: "2026-12-26T13:14:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 143/88=1.62 (need >=2)"
margin_diff: -0.375
margin_diff_pct: -18.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.939
max_drawdown_pct: 0.0
chg_30m_pct: 13.939
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.683
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5147 BLASTED

Coin: [[BLASTED-ac4ac24e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 143/88=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $44,291 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 143/88=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.939%, max drawdown 0.0%, 30m change 13.939%, first touch neither, hypothetical exit TIME_30M 11.683% → WIN
