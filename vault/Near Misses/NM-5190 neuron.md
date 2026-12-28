---
near_miss: "NM-5190"
symbol: "neuron"
contract: "0xc05830a0b77192AF141C3307762433662FC0025e"
detected_at: "2026-12-26T15:06:14-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.649e-05->6.257e-05 (-5.9%, need -5%..+10%), liq $20,653->$19,906 (-3.6%, need >=-5%), 5m +275% (need +50..+300), buys/sells 96/48=2.00 (need >=2) | failed: price -5.9% < -5% vs scout"
margin_diff: -0.9
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.079
max_drawdown_pct: 0.0
chg_30m_pct: 26.079
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.317
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "win"]
---
# Near miss NM-5190 neuron

Coin: [[neuron-c058025e]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.649e-05->6.257e-05 (-5.9%, need -5%..+10%), liq $20,653->$19,906 (-3.6%, need >=-5%), 5m +275% (need +50..+300), buys/sells 96/48=2.00 (need >=2) | failed: price -5.9% < -5% vs scout

## All checks
- [[Rule F1]] PASS: 5m +299% (need +50..+300), 1h +299% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $20,653 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/29=2.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 30.9%, hp n/r]
- [[Rule F8]] FAIL: F8 FAIL recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 6.649e-05->6.257e-05 (-5.9%, need -5%..+10%), liq $20,653->$19,906 (-3.6%, need >=-5%), 5m +275% (need +50..+300), buys/sells 96/48=2.00 (need >=2) | failed: price -5.9% < -5% vs scout

## 30-minute tracking
status done, max gain 26.079%, max drawdown 0.0%, 30m change 26.079%, first touch TP, hypothetical exit TP 23.317% → WIN
