---
near_miss: "NM-2554"
symbol: "INSTAR"
contract: "0x94A0bdB157Bf05689B804b840Bd6AFfD06FEcE7e"
detected_at: "2026-12-20T01:16:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 150/117=1.28 (need >=2)"
margin_diff: -0.718
margin_diff_pct: -35.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.643
chg_30m_pct: -2.643
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.571
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2554 INSTAR

Coin: [[INSTAR-94a0ce7e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 150/117=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +1058% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.70 (need >=0.82)
- [[Rule F3]] PASS: liq $34,264 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 150/117=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.643%, 30m change -2.643%, first touch neither, hypothetical exit F6_TIME -4.571% → LOSS
