---
near_miss: "NM-5404"
symbol: "clark"
contract: "0x09C29D0224A783e90F197b76339CbE89B086fcdc"
detected_at: "2026-12-27T10:53:54-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0002332->0.0002475 (+6.1%, need -5%..+10%), liq $47,363->$48,813 (+3.1%, need >=-5%), 5m +313% (need +50..+300), buys/sells 162/90=1.80 (need >=2) | failed: 5m now +313% outside +50..+300, buys/sells now 162/90=1.80 < 2"
margin_diff: 11.13
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.132
max_drawdown_pct: 0.0
chg_30m_pct: 6.132
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.03
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5404 clark

Coin: [[clark-09c2fcdc]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0002332->0.0002475 (+6.1%, need -5%..+10%), liq $47,363->$48,813 (+3.1%, need >=-5%), 5m +313% (need +50..+300), buys/sells 162/90=1.80 (need >=2) | failed: 5m now +313% outside +50..+300, buys/sells now 162/90=1.80 < 2

## All checks
- [[Rule F1]] PASS: 5m +289% (need +50..+300), 1h +289% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $47,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 146/71=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0002332->0.0002475 (+6.1%, need -5%..+10%), liq $47,363->$48,813 (+3.1%, need >=-5%), 5m +313% (need +50..+300), buys/sells 162/90=1.80 (need >=2) | failed: 5m now +313% outside +50..+300, buys/sells now 162/90=1.80 < 2

## 30-minute tracking
status done, max gain 6.132%, max drawdown 0.0%, 30m change 6.132%, first touch neither, hypothetical exit F6_TIME 4.03% → WIN
