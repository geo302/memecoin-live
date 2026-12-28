---
near_miss: "NM-5179"
symbol: "UBERDRIVER"
contract: "0x09FaF82AE75aB75e8f559dE44840895A7C420548"
detected_at: "2026-12-26T14:43:15-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 30s [fresh dexscreener pairs, cf MISS, try 1]: price 6.365e-05->7.781e-05 (+22.2%, need -5%..+10%), liq $20,074->$22,182 (+10.5%, need >=-5%), 5m +367% (need +50..+300), buys/sells 92/51=1.80 (need >=2) | failed: price +22.2% > +10% spike cap vs scout, 5m now +367% outside +50..+300, buys/sells now 92/51=1.80 < 2"
margin_diff: 27.25
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.517
max_drawdown_pct: -11.139
chg_30m_pct: 2.027
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -12.899
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-5179 UBERDRIVER

Coin: [[UBERDRIVER-09fa0548]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 30s [fresh dexscreener pairs, cf MISS, try 1]: price 6.365e-05->7.781e-05 (+22.2%, need -5%..+10%), liq $20,074->$22,182 (+10.5%, need >=-5%), 5m +367% (need +50..+300), buys/sells 92/51=1.80 (need >=2) | failed: price +22.2% > +10% spike cap vs scout, 5m now +367% outside +50..+300, buys/sells now 92/51=1.80 < 2

## All checks
- [[Rule F1]] PASS: 5m +282% (need +50..+300), 1h +282% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $20,074 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 69/31=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] FAIL: F8 FAIL recheck 30s [fresh dexscreener pairs, cf MISS, try 1]: price 6.365e-05->7.781e-05 (+22.2%, need -5%..+10%), liq $20,074->$22,182 (+10.5%, need >=-5%), 5m +367% (need +50..+300), buys/sells 92/51=1.80 (need >=2) | failed: price +22.2% > +10% spike cap vs scout, 5m now +367% outside +50..+300, buys/sells now 92/51=1.80 < 2

## 30-minute tracking
status done, max gain 14.517%, max drawdown -11.139%, 30m change 2.027%, first touch SL, hypothetical exit BREAKEVEN -12.899% → LOSS
