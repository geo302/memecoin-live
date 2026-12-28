---
near_miss: "NM-3853"
symbol: "AIGO"
contract: "0x1e9EfAddfdB8670c0c6F082d433bECdAA5fe524f"
detected_at: "2026-12-23T08:42:31-05:00"
failed_check: "F1"
failed_detail: "5m +15.25% (need +50..+300), 1h +2212% (need <= +3500)"
margin_diff: -34.75
margin_diff_pct: -69.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.769
chg_30m_pct: -13.953
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.987
hypothetical_outcome: "LOSS"
smart_wallet_count: 69
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3853 AIGO

Coin: [[AIGO-1e9e524f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +15.25% (need +50..+300), 1h +2212% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +15.25% (need +50..+300), 1h +2212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $65,446 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 204/101=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.769%, 30m change -13.953%, first touch SL, hypothetical exit STOP -10.987% → LOSS
