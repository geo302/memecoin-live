---
near_miss: "NM-4644"
symbol: "bOHM"
contract: "0xB200000000000000000000B3B49B223F572C6F13"
detected_at: "2026-12-25T07:25:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 161/103=1.56 (need >=2)"
margin_diff: -0.437
margin_diff_pct: -21.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.471
max_drawdown_pct: -28.473
chg_30m_pct: 17.92
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.454
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4644 bOHM

Coin: [[bOHM-b2006f13]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 161/103=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +62.09% (need +50..+300), 1h +304% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.68 (need >=0.82)
- [[Rule F3]] PASS: liq $48,604 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 161/103=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.471%, max drawdown -28.473%, 30m change 17.92%, first touch SL, hypothetical exit STOP -13.454% → LOSS
