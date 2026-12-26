---
near_miss: "NM-4851"
symbol: "Pyon"
contract: "0xb505F66694E0E3264566b1526A61aAeFF588943b"
detected_at: "2026-12-25T20:36:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/51=1.31 (need >=2)"
margin_diff: -0.686
margin_diff_pct: -34.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.299
max_drawdown_pct: -10.452
chg_30m_pct: 11.299
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.225
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4851 Pyon

Coin: [[Pyon-b505943b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/51=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $41,161 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/51=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.299%, max drawdown -10.452%, 30m change 11.299%, first touch SL, hypothetical exit STOP -12.225% → LOSS
