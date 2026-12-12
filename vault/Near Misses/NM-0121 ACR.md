---
near_miss: "NM-0121"
symbol: "ACR"
contract: "0x692eDc669e4F71d27316a27090ab9df233e28C76"
detected_at: "2026-12-04T01:22:38-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 8.045e-05->8.951e-05 (+11.3%, need -5%..+10%), liq $36,441->$38,750 (+6.3%, need >=-5%), 5m +153% (need +50..+150), buys/sells 93/37=2.51 (need >=2) | failed: price +11.3% > +10% spike cap vs scout, 5m now +153% outside +50..+150"
margin_diff: 16.26
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 161.032
max_drawdown_pct: 0.0
chg_30m_pct: 112.927
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.083
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-0121 ACR

Coin: [[ACR-692e8c76]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 8.045e-05->8.951e-05 (+11.3%, need -5%..+10%), liq $36,441->$38,750 (+6.3%, need >=-5%), 5m +153% (need +50..+150), buys/sells 93/37=2.51 (need >=2) | failed: price +11.3% > +10% spike cap vs scout, 5m now +153% outside +50..+150

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $36,441 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/36=2.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 8.045e-05->8.951e-05 (+11.3%, need -5%..+10%), liq $36,441->$38,750 (+6.3%, need >=-5%), 5m +153% (need +50..+150), buys/sells 93/37=2.51 (need >=2) | failed: price +11.3% > +10% spike cap vs scout, 5m now +153% outside +50..+150

## 30-minute tracking
status done, max gain 161.032%, max drawdown 0.0%, 30m change 112.927%, first touch TP, hypothetical exit TP 22.083% → WIN
