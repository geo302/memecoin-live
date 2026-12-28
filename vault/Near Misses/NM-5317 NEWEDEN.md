---
near_miss: "NM-5317"
symbol: "NEWEDEN"
contract: "0xB20000000000000000000076512a2E3024808A06"
detected_at: "2026-12-26T22:06:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 174/135=1.29 (need >=2)"
margin_diff: -0.711
margin_diff_pct: -35.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -38.677
chg_30m_pct: -23.02
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.114
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5317 NEWEDEN

Coin: [[NEWEDEN-b2008a06]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 174/135=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +235% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.31 (need >=0.82)
- [[Rule F3]] PASS: liq $112,750 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 174/135=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -38.677%, 30m change -23.02%, first touch SL, hypothetical exit STOP -17.114% → LOSS
