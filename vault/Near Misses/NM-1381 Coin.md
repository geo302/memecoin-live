---
near_miss: "NM-1381"
symbol: "Coin"
contract: "0xB20000000000000000000086d8a11C6958078BF4"
detected_at: "2026-12-17T08:01:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 101/60=1.68 (need >=2)"
margin_diff: -0.317
margin_diff_pct: -15.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.537
max_drawdown_pct: -92.577
chg_30m_pct: -92.577
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.738
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1381 Coin

Coin: [[Coin-b2008bf4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 101/60=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +1247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $45,716 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 101/60=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 57.537%, max drawdown -92.577%, 30m change -92.577%, first touch TP, hypothetical exit TP 45.738% → WIN
