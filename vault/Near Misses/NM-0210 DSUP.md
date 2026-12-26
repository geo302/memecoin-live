---
near_miss: "NM-0210"
symbol: "DSUP"
contract: "0xb2000000000000000000000F67266f0c0492398C"
detected_at: "2026-12-07T17:06:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.352
margin_diff_pct: -42.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 79.327
max_drawdown_pct: -1.682
chg_30m_pct: 76.758
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.024
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0210 DSUP

Coin: [[DSUP-b200398c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $29,075 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 43/18=2.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 79.327%, max drawdown -1.682%, 30m change 76.758%, first touch TP, hypothetical exit TP 42.024% → WIN
