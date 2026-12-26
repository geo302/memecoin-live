---
near_miss: "NM-5031"
symbol: "Freenet"
contract: "0x86921E6010c5Effe8e365b69BF82F9b075A0Ad9c"
detected_at: "2026-12-26T06:10:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/67=1.27 (need >=2)"
margin_diff: -0.731
margin_diff_pct: -36.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.405
max_drawdown_pct: -19.523
chg_30m_pct: -11.786
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.117
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5031 Freenet

Coin: [[Freenet-8692ad9c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/67=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +275% (need +50..+300), 1h +275% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $45,929 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/67=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.405%, max drawdown -19.523%, 30m change -11.786%, first touch SL, hypothetical exit STOP -21.117% → LOSS
