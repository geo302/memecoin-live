---
near_miss: "NM-5219"
symbol: "BEEBRAIN"
contract: "0x6352C6dF67Dd394e35072858c27b236b1a2E0848"
detected_at: "2026-12-26T16:09:36-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001198->0.0001592 (+32.9%, need -5%..+10%), liq $33,712->$38,858 (+15.3%, need >=-5%), 5m +169% (need +50..+300), buys/sells 97/50=1.94 (need >=2) | failed: price +32.9% > +10% spike cap vs scout, buys/sells now 97/50=1.94 < 2"
margin_diff: 37.89
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.005
max_drawdown_pct: 0.0
chg_30m_pct: 53.005
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 49.975
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5219 BEEBRAIN

Coin: [[BEEBRAIN-63520848]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001198->0.0001592 (+32.9%, need -5%..+10%), liq $33,712->$38,858 (+15.3%, need >=-5%), 5m +169% (need +50..+300), buys/sells 97/50=1.94 (need >=2) | failed: price +32.9% > +10% spike cap vs scout, buys/sells now 97/50=1.94 < 2

## All checks
- [[Rule F1]] PASS: 5m +102% (need +50..+300), 1h +102% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,712 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 72/35=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001198->0.0001592 (+32.9%, need -5%..+10%), liq $33,712->$38,858 (+15.3%, need >=-5%), 5m +169% (need +50..+300), buys/sells 97/50=1.94 (need >=2) | failed: price +32.9% > +10% spike cap vs scout, buys/sells now 97/50=1.94 < 2

## 30-minute tracking
status done, max gain 53.005%, max drawdown 0.0%, 30m change 53.005%, first touch TP, hypothetical exit TP 49.975% → WIN
