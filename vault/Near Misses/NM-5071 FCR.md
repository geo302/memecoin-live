---
near_miss: "NM-5071"
symbol: "FCR"
contract: "0xdEb3a1509444E6Fe6e71B28E0793e70d67D74067"
detected_at: "2026-12-26T08:35:28-05:00"
failed_check: "WP"
failed_detail: "winner_pattern unmet: age>=6h/unknown (needs fresh_launch <6h); 1h +99.61% < +100%; 1h buys 14 < 25"
margin_diff: null
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 0.305
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.92
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/WP", "tracking"]
---
# Near miss NM-5071 FCR

Coin: [[FCR-deb34067]]  ·  Failed only: [[Rule WP]]  ·  [[Near Misses]]

Never traded. Failed **WP**: winner_pattern unmet: age>=6h/unknown (needs fresh_launch <6h); 1h +99.61% < +100%; 1h buys 14 < 25

## All checks
- [[Rule F1]] PASS: 5m +91.64% (need +50..+300), 1h +99.61% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.93 (need >=0.82)
- [[Rule F3]] PASS: liq $22,733 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 14/6=2.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.6 (need >=12)
- [[Rule WP]] FAIL: winner_pattern unmet: age>=6h/unknown (needs fresh_launch <6h); 1h +99.61% < +100%; 1h buys 14 < 25
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status tracking, max gain 0.305%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit F6_TIME -1.92% → tracking
