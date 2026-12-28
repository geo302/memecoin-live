---
near_miss: "NM-4847"
symbol: "PEPE++"
contract: "0x9449899bb0d82b430d7cF311f03ACA355625d660"
detected_at: "2026-12-25T20:24:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/82=1.09 (need >=2)"
margin_diff: -0.915
margin_diff_pct: -45.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.576
max_drawdown_pct: -21.966
chg_30m_pct: -21.966
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -23.512
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4847 PEPE

Coin: [[PEPE-9449d660]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/82=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $44,658 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/82=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 24.0%, hp n/r]

## 30-minute tracking
status done, max gain 0.576%, max drawdown -21.966%, 30m change -21.966%, first touch SL, hypothetical exit STOP -23.512% → LOSS
