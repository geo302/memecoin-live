---
near_miss: "NM-5139"
symbol: "BLASTED"
contract: "0x98aa19d9a6880f5b932c660c362f84d48853bf15"
detected_at: "2026-12-26T12:51:17-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh chain feed (on-chain), cf None, try 1]: price 0.000147762->0.000190146 (+28.7%, need -5%..+10%), liq $34,695->$41,443 (+19.4%, need >=-5%), 5m +221.11% (need +50..+300), buys/sells 105/56=1.88 (need >=2) | failed: price +28.7% > +10% spike cap vs scout, buys/sells now 105/56=1.88 < 2"
margin_diff: 33.68
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 73.252
max_drawdown_pct: 0.0
chg_30m_pct: 73.252
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 69.821
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5139 BLASTED

Coin: [[BLASTED-98aabf15]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh chain feed (on-chain), cf None, try 1]: price 0.000147762->0.000190146 (+28.7%, need -5%..+10%), liq $34,695->$41,443 (+19.4%, need >=-5%), 5m +221.11% (need +50..+300), buys/sells 105/56=1.88 (need >=2) | failed: price +28.7% > +10% spike cap vs scout, buys/sells now 105/56=1.88 < 2

## All checks
- [[Rule F1]] PASS: 5m +149.53% (need +50..+300), 1h +149.53% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $34,695 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 82/41=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh chain feed (on-chain), cf None, try 1]: price 0.000147762->0.000190146 (+28.7%, need -5%..+10%), liq $34,695->$41,443 (+19.4%, need >=-5%), 5m +221.11% (need +50..+300), buys/sells 105/56=1.88 (need >=2) | failed: price +28.7% > +10% spike cap vs scout, buys/sells now 105/56=1.88 < 2

## 30-minute tracking
status done, max gain 73.252%, max drawdown 0.0%, 30m change 73.252%, first touch TP, hypothetical exit TP 69.821% → WIN
