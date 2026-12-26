---
near_miss: "NM-3593"
symbol: "RATTLE"
contract: "0xB13b2f4A8614719a6Be90393dD467C71B419e90e"
detected_at: "2026-12-22T16:33:56-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.75 (need >=0.82)"
margin_diff: -0.072
margin_diff_pct: -8.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 673.388
max_drawdown_pct: -40.403
chg_30m_pct: 673.388
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.97
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3593 RATTLE

Coin: [[RATTLE-b13be90e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.75 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.75 (need >=0.82)
- [[Rule F3]] PASS: liq $21,060 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 31/9=3.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 673.388%, max drawdown -40.403%, 30m change 673.388%, first touch TP, hypothetical exit TP 41.97% → WIN
