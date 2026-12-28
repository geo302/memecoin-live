---
near_miss: "NM-4866"
symbol: "ARMSTRONG"
contract: "0xb20000000000000000000082680f11d8E76a1e42"
detected_at: "2026-12-25T21:15:35-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.51 (need >=0.82)"
margin_diff: -0.309
margin_diff_pct: -37.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 137.735
max_drawdown_pct: -15.198
chg_30m_pct: 65.975
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.877
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4866 ARMSTRONG

Coin: [[ARMSTRONG-b2001e42]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.51 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +81.94% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.51 (need >=0.82)
- [[Rule F3]] PASS: liq $32,741 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 75/36=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 137.735%, max drawdown -15.198%, 30m change 65.975%, first touch SL, hypothetical exit STOP -16.877% → LOSS
