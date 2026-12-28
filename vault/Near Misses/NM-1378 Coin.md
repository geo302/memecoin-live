---
near_miss: "NM-1378"
symbol: "Coin"
contract: "0x0c1d03F3C208BCC195e36Ef02f4405C24E978FD1"
detected_at: "2026-12-17T07:59:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/56=1.66 (need >=2)"
margin_diff: -0.339
margin_diff_pct: -16.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.56
max_drawdown_pct: -42.89
chg_30m_pct: 0.018
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.11
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1378 Coin

Coin: [[Coin-0c1d8fd1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/56=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +96.73% (need +50..+300), 1h +876% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.42 (need >=0.82)
- [[Rule F3]] PASS: liq $30,258 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/56=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.56%, max drawdown -42.89%, 30m change 0.018%, first touch SL, hypothetical exit STOP -11.11% → LOSS
