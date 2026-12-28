---
near_miss: "NM-3191"
symbol: "RATTLE"
contract: "0xb20000000000000000000025e9584ed094352f03"
detected_at: "2026-12-21T15:08:36-05:00"
failed_check: "F1"
failed_detail: "5m +49.18% (need +50..+300), 1h +936% (need <= +3500)"
margin_diff: -0.82
margin_diff_pct: -1.64
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.31
max_drawdown_pct: -47.593
chg_30m_pct: -21.875
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.221
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3191 RATTLE

Coin: [[RATTLE-b2002f03]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +49.18% (need +50..+300), 1h +936% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +49.18% (need +50..+300), 1h +936% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $56,420 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 99/47=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 44.31%, max drawdown -47.593%, 30m change -21.875%, first touch SL, hypothetical exit STOP -12.221% → LOSS
