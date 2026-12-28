---
near_miss: "NM-1492"
symbol: "GROK"
contract: "0xD97930eEB813E7723b9680BAfEA447CC8073964E"
detected_at: "2026-12-17T15:02:17-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.425e-05->4.994e-05 (+45.8%, need -5%..+10%), liq $26,785->$34,546 (+29.0%, need >=-5%), 5m +402% (need +50..+300), buys/sells 51/21=2.43 (need >=2) | failed: price +45.8% > +10% spike cap vs scout, 5m now +402% outside +50..+300"
margin_diff: 50.81
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 418.54
max_drawdown_pct: 0.0
chg_30m_pct: 288.029
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.455
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-1492 GROK

Coin: [[GROK-d979964e]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.425e-05->4.994e-05 (+45.8%, need -5%..+10%), liq $26,785->$34,546 (+29.0%, need >=-5%), 5m +402% (need +50..+300), buys/sells 51/21=2.43 (need >=2) | failed: price +45.8% > +10% spike cap vs scout, 5m now +402% outside +50..+300

## All checks
- [[Rule F1]] PASS: 5m +244% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $26,785 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 37/12=3.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.425e-05->4.994e-05 (+45.8%, need -5%..+10%), liq $26,785->$34,546 (+29.0%, need >=-5%), 5m +402% (need +50..+300), buys/sells 51/21=2.43 (need >=2) | failed: price +45.8% > +10% spike cap vs scout, 5m now +402% outside +50..+300

## 30-minute tracking
status done, max gain 418.54%, max drawdown 0.0%, 30m change 288.029%, first touch TP, hypothetical exit TP 53.455% → WIN
