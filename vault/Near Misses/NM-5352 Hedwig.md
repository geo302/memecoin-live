---
near_miss: "NM-5352"
symbol: "Hedwig"
contract: "0x4b9Cf8636984680485452CDE542077fbE8daA68A"
detected_at: "2026-12-27T00:19:43-05:00"
failed_check: "F8"
failed_detail: "[pause-restarted x2: on-chain 4.63791e-36->4.63791e-36] F8 FAIL recheck 305s [fresh dexscreener pairs, cf MISS, try 1]: price 0.00014->0.000222 (+0.0%, need -5%..+10%), liq $36,441->$45,890 (+0.0%, need >=-5%), 5m +5.01% (need +50..+300), buys/sells 162/88=1.84 (need >=2) | failed: 5m now +5.01% outside +50..+300, buys/sells now 162/88=1.84 < 2"
margin_diff: 5.0
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.571
max_drawdown_pct: 0.0
chg_30m_pct: 58.571
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.431
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5352 Hedwig

Coin: [[Hedwig-4b9ca68a]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: [pause-restarted x2: on-chain 4.63791e-36->4.63791e-36] F8 FAIL recheck 305s [fresh dexscreener pairs, cf MISS, try 1]: price 0.00014->0.000222 (+0.0%, need -5%..+10%), liq $36,441->$45,890 (+0.0%, need >=-5%), 5m +5.01% (need +50..+300), buys/sells 162/88=1.84 (need >=2) | failed: 5m now +5.01% outside +50..+300, buys/sells now 162/88=1.84 < 2

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $36,441 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/47=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: [pause-restarted x2: on-chain 4.63791e-36->4.63791e-36] F8 FAIL recheck 305s [fresh dexscreener pairs, cf MISS, try 1]: price 0.00014->0.000222 (+0.0%, need -5%..+10%), liq $36,441->$45,890 (+0.0%, need >=-5%), 5m +5.01% (need +50..+300), buys/sells 162/88=1.84 (need >=2) | failed: 5m now +5.01% outside +50..+300, buys/sells now 162/88=1.84 < 2

## 30-minute tracking
status done, max gain 58.571%, max drawdown 0.0%, 30m change 58.571%, first touch TP, hypothetical exit TP 55.431% → WIN
