---
near_miss: "NM-4724"
symbol: "TAPP"
contract: "0xD5C691faE1069747Eee06636f041EAdb051b29C3"
detected_at: "2026-12-25T13:12:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/60=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.486
max_drawdown_pct: 0.0
chg_30m_pct: 33.486
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.843
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4724 TAPP

Coin: [[TAPP-d5c629c3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/60=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $43,049 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/60=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.486%, max drawdown 0.0%, 30m change 33.486%, first touch TP, hypothetical exit TP 30.843% → WIN
