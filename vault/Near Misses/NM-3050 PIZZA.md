---
near_miss: "NM-3050"
symbol: "PIZZA"
contract: "0xb2000000000000000000005a4A3f83e439e02d01"
detected_at: "2026-12-21T06:09:18-05:00"
failed_check: "F3"
failed_detail: "liq $16,091 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3909
margin_diff_pct: -19.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -84.715
chg_30m_pct: -84.695
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -41.947
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-3050 PIZZA

Coin: [[PIZZA-b2002d01]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,091 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +334% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.33 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,091 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 148/52=2.85 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -84.715%, 30m change -84.695%, first touch SL, hypothetical exit STOP -41.947% → LOSS
