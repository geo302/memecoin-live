---
near_miss: "NM-2893"
symbol: "InkLaunch"
contract: "0x2078e696212E94E45D0a61771b0a5F5B81f6bbA4"
detected_at: "2026-12-20T18:10:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/81=1.17 (need >=2)"
margin_diff: -0.827
margin_diff_pct: -41.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.413
max_drawdown_pct: 0.0
chg_30m_pct: 15.413
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.128
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2893 InkLaunch

Coin: [[InkLaunch-2078bba4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/81=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $41,723 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/81=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.413%, max drawdown 0.0%, 30m change 15.413%, first touch neither, hypothetical exit TIME_30M 13.128% → WIN
