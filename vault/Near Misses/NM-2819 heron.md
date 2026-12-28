---
near_miss: "NM-2819"
symbol: "heron"
contract: "0xb200000000000000000000771A4F76b5AaC3089d"
detected_at: "2026-12-20T14:38:32-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.32e-05->4.565e-05 (+37.5%, need -5%..+10%), liq $29,890->$37,721 (+26.2%, need >=-5%), 5m +194% (need +50..+300), buys/sells 69/29=2.38 (need >=2) | failed: price +37.5% > +10% spike cap vs scout"
margin_diff: 42.5
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 515.964
max_drawdown_pct: 0.0
chg_30m_pct: 515.964
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.777
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-2819 heron

Coin: [[heron-b200089d]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.32e-05->4.565e-05 (+37.5%, need -5%..+10%), liq $29,890->$37,721 (+26.2%, need >=-5%), 5m +194% (need +50..+300), buys/sells 69/29=2.38 (need >=2) | failed: price +37.5% > +10% spike cap vs scout

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $29,890 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/23=2.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.32e-05->4.565e-05 (+37.5%, need -5%..+10%), liq $29,890->$37,721 (+26.2%, need >=-5%), 5m +194% (need +50..+300), buys/sells 69/29=2.38 (need >=2) | failed: price +37.5% > +10% spike cap vs scout

## 30-minute tracking
status done, max gain 515.964%, max drawdown 0.0%, 30m change 515.964%, first touch TP, hypothetical exit TP 34.777% → WIN
