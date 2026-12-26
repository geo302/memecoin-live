---
near_miss: "NM-3728"
symbol: "gooncoin"
contract: "0xB200000000000000000000210eFC700c6bb7E401"
detected_at: "2026-12-23T00:53:26-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.667e-05->4.111e-05 (+12.1%, need -5%..+10%), liq $20,048->$21,487 (+7.2%, need >=-5%), 5m +178% (need +50..+300), buys/sells 184/82=2.24 (need >=2) | failed: price +12.1% > +10% spike cap vs scout"
margin_diff: 17.11
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 135.806
max_drawdown_pct: -89.332
chg_30m_pct: -89.332
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.992
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-3728 gooncoin

Coin: [[gooncoin-b200e401]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.667e-05->4.111e-05 (+12.1%, need -5%..+10%), liq $20,048->$21,487 (+7.2%, need >=-5%), 5m +178% (need +50..+300), buys/sells 184/82=2.24 (need >=2) | failed: price +12.1% > +10% spike cap vs scout

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +560% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.38 (need >=0.82)
- [[Rule F3]] PASS: liq $20,048 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 178/80=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.667e-05->4.111e-05 (+12.1%, need -5%..+10%), liq $20,048->$21,487 (+7.2%, need >=-5%), 5m +178% (need +50..+300), buys/sells 184/82=2.24 (need >=2) | failed: price +12.1% > +10% spike cap vs scout

## 30-minute tracking
status done, max gain 135.806%, max drawdown -89.332%, 30m change -89.332%, first touch TP, hypothetical exit TP 19.992% → WIN
