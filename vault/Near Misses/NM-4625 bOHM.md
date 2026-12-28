---
near_miss: "NM-4625"
symbol: "bOHM"
contract: "0xE87aB06Eb31980E2f0c09D39F69bD36d58CA58c3"
detected_at: "2026-12-25T06:04:08-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.215
margin_diff_pct: -26.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 515.912
max_drawdown_pct: -21.66
chg_30m_pct: 489.265
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -23.211
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4625 bOHM

Coin: [[bOHM-e87a58c3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +117% (need +50..+300), 1h +117% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $23,545 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 38/15=2.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 515.912%, max drawdown -21.66%, 30m change 489.265%, first touch SL, hypothetical exit STOP -23.211% → LOSS
