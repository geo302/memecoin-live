---
near_miss: "NM-0404"
symbol: "ACR"
contract: "0x6445d36c9Ef728711D5C1AABda5879c28315b482"
detected_at: "2026-12-10T21:51:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/60=1.60 (need >=2)"
margin_diff: -0.4
margin_diff_pct: -20.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 115.715
max_drawdown_pct: 0.0
chg_30m_pct: 16.752
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.276
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0404 ACR

Coin: [[ACR-6445b482]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/60=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +846% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $29,917 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/60=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 115.715%, max drawdown 0.0%, 30m change 16.752%, first touch TP, hypothetical exit TP 38.276% → WIN
