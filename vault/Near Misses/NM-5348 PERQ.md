---
near_miss: "NM-5348"
symbol: "PERQ"
contract: "0xeB5C01d5d81e85517371911d2Fe1C198A8fC6E37"
detected_at: "2026-12-26T23:51:51-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.646e-05->5.126e-05 (-22.9%, need -5%..+10%), liq $20,490->$17,995 (-12.2%, need >=-5%), 5m +208% (need +50..+300), buys/sells 70/32=2.19 (need >=2) | failed: price -22.9% < -5% vs scout, liq -12.2% < -5% vs scout"
margin_diff: -17.87
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -20.358
chg_30m_pct: -7.584
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.935
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-5348 PERQ

Coin: [[PERQ-eb5c6e37]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.646e-05->5.126e-05 (-22.9%, need -5%..+10%), liq $20,490->$17,995 (-12.2%, need >=-5%), 5m +208% (need +50..+300), buys/sells 70/32=2.19 (need >=2) | failed: price -22.9% < -5% vs scout, liq -12.2% < -5% vs scout

## All checks
- [[Rule F1]] PASS: 5m +299% (need +50..+300), 1h +299% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $20,490 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/20=2.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 6.646e-05->5.126e-05 (-22.9%, need -5%..+10%), liq $20,490->$17,995 (-12.2%, need >=-5%), 5m +208% (need +50..+300), buys/sells 70/32=2.19 (need >=2) | failed: price -22.9% < -5% vs scout, liq -12.2% < -5% vs scout

## 30-minute tracking
status done, max gain 0.0%, max drawdown -20.358%, 30m change -7.584%, first touch SL, hypothetical exit STOP -21.935% → LOSS
