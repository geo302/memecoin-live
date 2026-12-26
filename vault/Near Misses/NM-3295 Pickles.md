---
near_miss: "NM-3295"
symbol: "Pickles"
contract: "0xF7e9b67E41feD8F17b88B939C9e9207CF1C6D102"
detected_at: "2026-12-21T22:08:51-05:00"
failed_check: "F1"
failed_detail: "5m +20.1% (need +50..+300), 1h +254% (need <= +3500)"
margin_diff: -29.9
margin_diff_pct: -59.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -68.95
chg_30m_pct: -68.95
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.172
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3295 Pickles

Coin: [[Pickles-f7e9d102]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +20.1% (need +50..+300), 1h +254% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +20.1% (need +50..+300), 1h +254% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $20,778 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 194/82=2.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -68.95%, 30m change -68.95%, first touch SL, hypothetical exit STOP -16.172% → LOSS
