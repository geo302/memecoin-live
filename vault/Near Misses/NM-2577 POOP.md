---
near_miss: "NM-2577"
symbol: "POOP"
contract: "0x94b15BedAbB4d32502474b6818F2aC888F860dd1"
detected_at: "2026-12-20T02:30:24-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.78 (need >=0.82)"
margin_diff: -0.044
margin_diff_pct: -5.37
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.658
max_drawdown_pct: -15.929
chg_30m_pct: 4.259
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.786
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2577 POOP

Coin: [[POOP-94b10dd1]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.78 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +286% (need +50..+300), 1h +286% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.78 (need >=0.82)
- [[Rule F3]] PASS: liq $22,628 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 38/18=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 9.658%, max drawdown -15.929%, 30m change 4.259%, first touch SL, hypothetical exit STOP -15.786% → LOSS
