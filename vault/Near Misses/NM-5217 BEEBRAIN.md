---
near_miss: "NM-5217"
symbol: "BEEBRAIN"
contract: "0x36515C0D8589179fa7552E4faeb2Cd3aC1921CAE"
detected_at: "2026-12-26T16:03:58-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.445e-05->8.766e-05 (+36.0%, need -5%..+10%), liq $20,176->$23,532 (+16.6%, need >=-5%), 5m +426% (need +50..+300), buys/sells 131/73=1.79 (need >=2) | failed: price +36.0% > +10% spike cap vs scout, 5m now +426% outside +50..+300, buys/sells now 131/73=1.79 < 2"
margin_diff: 41.01
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.663
max_drawdown_pct: 0.0
chg_30m_pct: 15.019
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.779
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5217 BEEBRAIN

Coin: [[BEEBRAIN-36511cae]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.445e-05->8.766e-05 (+36.0%, need -5%..+10%), liq $20,176->$23,532 (+16.6%, need >=-5%), 5m +426% (need +50..+300), buys/sells 131/73=1.79 (need >=2) | failed: price +36.0% > +10% spike cap vs scout, 5m now +426% outside +50..+300, buys/sells now 131/73=1.79 < 2

## All checks
- [[Rule F1]] PASS: 5m +287% (need +50..+300), 1h +287% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.34 (need >=0.82)
- [[Rule F3]] PASS: liq $20,176 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/38=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.445e-05->8.766e-05 (+36.0%, need -5%..+10%), liq $20,176->$23,532 (+16.6%, need >=-5%), 5m +426% (need +50..+300), buys/sells 131/73=1.79 (need >=2) | failed: price +36.0% > +10% spike cap vs scout, 5m now +426% outside +50..+300, buys/sells now 131/73=1.79 < 2

## 30-minute tracking
status done, max gain 45.663%, max drawdown 0.0%, 30m change 15.019%, first touch TP, hypothetical exit TP 42.779% → WIN
