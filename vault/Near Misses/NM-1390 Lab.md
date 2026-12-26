---
near_miss: "NM-1390"
symbol: "Lab"
contract: "0x981ef449b0Df15767B0B9082E28Ac2235f46DCda"
detected_at: "2026-12-17T08:36:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/72=1.03 (need >=2)"
margin_diff: -0.972
margin_diff_pct: -48.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.019
max_drawdown_pct: 0.0
chg_30m_pct: 14.019
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.762
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1390 Lab

Coin: [[Lab-981edcda]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/72=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $35,383 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/72=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 14.019%, max drawdown 0.0%, 30m change 14.019%, first touch neither, hypothetical exit TIME_30M 11.762% → WIN
