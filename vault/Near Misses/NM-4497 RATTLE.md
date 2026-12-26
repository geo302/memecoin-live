---
near_miss: "NM-4497"
symbol: "RATTLE"
contract: "0xB200000000000000000000255d8130cbA69090Fb"
detected_at: "2026-12-24T22:32:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 157/96=1.64 (need >=2)"
margin_diff: -0.365
margin_diff_pct: -18.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.96
max_drawdown_pct: -14.082
chg_30m_pct: -14.082
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.817
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4497 RATTLE

Coin: [[RATTLE-b20090fb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 157/96=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.22% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $72,972 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 157/96=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 5.96%, max drawdown -14.082%, 30m change -14.082%, first touch SL, hypothetical exit STOP -12.817% → LOSS
