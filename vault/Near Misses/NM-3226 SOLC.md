---
near_miss: "NM-3226"
symbol: "SOLC"
contract: "0x135fDafcAf56bacA74BfD99965B033cFB9d1c4f7"
detected_at: "2026-12-21T17:24:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/66=1.26 (need >=2)"
margin_diff: -0.742
margin_diff_pct: -37.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.053
max_drawdown_pct: 0.0
chg_30m_pct: 17.053
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.736
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3226 SOLC

Coin: [[SOLC-135fc4f7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/66=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +233% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $40,655 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/66=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.053%, max drawdown 0.0%, 30m change 17.053%, first touch neither, hypothetical exit TIME_30M 14.736% → WIN
