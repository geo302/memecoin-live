---
near_miss: "NM-0343"
symbol: "ACR"
contract: "0x97a7273f62FEe52ebEbC2651cDF4B4568dAD6e09"
detected_at: "2026-12-09T13:40:13-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.81 (need >=0.82)"
margin_diff: -0.013
margin_diff_pct: -1.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 345.275
max_drawdown_pct: -21.068
chg_30m_pct: 321.367
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.631
hypothetical_outcome: "LOSS"
smart_wallet_count: 32
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0343 ACR

Coin: [[ACR-97a76e09]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.81 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.81 (need >=0.82)
- [[Rule F3]] PASS: liq $20,873 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/22=2.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 345.275%, max drawdown -21.068%, 30m change 321.367%, first touch SL, hypothetical exit STOP -22.631% → LOSS
