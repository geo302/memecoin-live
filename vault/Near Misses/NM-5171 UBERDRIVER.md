---
near_miss: "NM-5171"
symbol: "UBERDRIVER"
contract: "0x00b192fA57F129e9d5eb9135cE672B1941b26B88"
detected_at: "2026-12-26T14:19:43-05:00"
failed_check: "F1"
failed_detail: "5m +304% (need +50..+300), 1h +304% (need <= +3500)"
margin_diff: 4.0
margin_diff_pct: 1.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.628
max_drawdown_pct: -9.175
chg_30m_pct: 27.628
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.973
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5171 UBERDRIVER

Coin: [[UBERDRIVER-00b16b88]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +304% (need +50..+300), 1h +304% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +304% (need +50..+300), 1h +304% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $20,806 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/38=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 27.628%, max drawdown -9.175%, 30m change 27.628%, first touch SL, hypothetical exit STOP -10.973% → LOSS
