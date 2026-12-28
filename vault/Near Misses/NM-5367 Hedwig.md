---
near_miss: "NM-5367"
symbol: "Hedwig"
contract: "0xA8D658289512fd72ef6c48430919BfF400fd5d87"
detected_at: "2026-12-27T01:20:34-05:00"
failed_check: "F8"
failed_detail: "[pause-restarted x1: on-chain 4.63667e-36->4.63667e-36] F8 FAIL recheck 1414s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001834->0.0001859 (+0.0%, need -5%..+10%), liq $41,731->$0 (-100.0%, need >=-5%), 5m +0% (need +50..+300), buys/sells 110/59=1.86 (need >=2) | failed: liq -100.0% < -5% vs scout, 5m now +0% outside +50..+300, buys/sells now 110/59=1.86 < 2"
margin_diff: 5.0
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.363
max_drawdown_pct: 0.0
chg_30m_pct: 1.363
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.644
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-5367 Hedwig

Coin: [[Hedwig-a8d65d87]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: [pause-restarted x1: on-chain 4.63667e-36->4.63667e-36] F8 FAIL recheck 1414s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001834->0.0001859 (+0.0%, need -5%..+10%), liq $41,731->$0 (-100.0%, need >=-5%), 5m +0% (need +50..+300), buys/sells 110/59=1.86 (need >=2) | failed: liq -100.0% < -5% vs scout, 5m now +0% outside +50..+300, buys/sells now 110/59=1.86 < 2

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $41,731 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/40=2.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: [pause-restarted x1: on-chain 4.63667e-36->4.63667e-36] F8 FAIL recheck 1414s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001834->0.0001859 (+0.0%, need -5%..+10%), liq $41,731->$0 (-100.0%, need >=-5%), 5m +0% (need +50..+300), buys/sells 110/59=1.86 (need >=2) | failed: liq -100.0% < -5% vs scout, 5m now +0% outside +50..+300, buys/sells now 110/59=1.86 < 2

## 30-minute tracking
status done, max gain 1.363%, max drawdown 0.0%, 30m change 1.363%, first touch neither, hypothetical exit F6_TIME -0.644% → LOSS
