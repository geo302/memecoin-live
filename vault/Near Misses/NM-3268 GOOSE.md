---
near_miss: "NM-3268"
symbol: "GOOSE"
contract: "0x5cA37d78053099D32bb77000026Bb10a2eaBa022"
detected_at: "2026-12-21T20:45:19-05:00"
failed_check: "F1"
failed_detail: "5m +36463% (need +50..+300), 1h +36463% (need <= +3500)"
margin_diff: 36163.0
margin_diff_pct: 12054.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.509
max_drawdown_pct: -99.792
chg_30m_pct: -99.792
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.932
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3268 GOOSE

Coin: [[GOOSE-5ca3a022]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +36463% (need +50..+300), 1h +36463% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +36463% (need +50..+300), 1h +36463% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $63,557 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/17=3.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 8.509%, max drawdown -99.792%, 30m change -99.792%, first touch SL, hypothetical exit STOP -15.932% → LOSS
