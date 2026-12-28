---
near_miss: "NM-5340"
symbol: "Hedwig"
contract: "0x6fF1A9923D4D0e7247E70c48ef168c41EC89970f"
detected_at: "2026-12-26T23:33:36-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001585->0.0002092 (+32.0%, need -5%..+10%), liq $38,780->$44,550 (+14.9%, need >=-5%), 5m +253% (need +50..+300), buys/sells 109/58=1.88 (need >=2) | failed: price +32.0% > +10% spike cap vs scout, buys/sells now 109/58=1.88 < 2"
margin_diff: 36.99
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.438
max_drawdown_pct: 0.0
chg_30m_pct: 36.845
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 50.4
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5340 Hedwig

Coin: [[Hedwig-6ff1970f]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001585->0.0002092 (+32.0%, need -5%..+10%), liq $38,780->$44,550 (+14.9%, need >=-5%), 5m +253% (need +50..+300), buys/sells 109/58=1.88 (need >=2) | failed: price +32.0% > +10% spike cap vs scout, buys/sells now 109/58=1.88 < 2

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $38,780 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/44=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001585->0.0002092 (+32.0%, need -5%..+10%), liq $38,780->$44,550 (+14.9%, need >=-5%), 5m +253% (need +50..+300), buys/sells 109/58=1.88 (need >=2) | failed: price +32.0% > +10% spike cap vs scout, buys/sells now 109/58=1.88 < 2

## 30-minute tracking
status done, max gain 53.438%, max drawdown 0.0%, 30m change 36.845%, first touch TP, hypothetical exit TP 50.4% → WIN
