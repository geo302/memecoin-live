---
near_miss: "NM-1876"
symbol: "CHERNOBYL"
contract: "0x93401DB9f66afd630Dd64e9C43b0B305bA47a2e2"
detected_at: "2026-12-18T15:22:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/60=1.13 (need >=2)"
margin_diff: -0.867
margin_diff_pct: -43.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.146
max_drawdown_pct: 0.0
chg_30m_pct: 8.146
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.004
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1876 CHERNOBYL

Coin: [[CHERNOBYL-9340a2e2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/60=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $36,893 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/60=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 8.146%, max drawdown 0.0%, 30m change 8.146%, first touch neither, hypothetical exit F6_TIME 6.004% → WIN
