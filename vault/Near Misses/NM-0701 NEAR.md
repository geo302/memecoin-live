---
near_miss: "NM-0701"
symbol: "NEAR"
contract: "0xbE68a5d56fBb908999F1f0Af36488486A815d2c3"
detected_at: "2026-12-14T04:27:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 332/191=1.74 (need >=2)"
margin_diff: -0.262
margin_diff_pct: -13.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.332
max_drawdown_pct: -34.144
chg_30m_pct: -19.726
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -35.448
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0701 NEAR

Coin: [[NEAR-be68d2c3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 332/191=1.74 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +58.95% (need +50..+300), 1h +3305% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.83 (need >=0.82)
- [[Rule F3]] PASS: liq $70,656 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 332/191=1.74 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 9.332%, max drawdown -34.144%, 30m change -19.726%, first touch SL, hypothetical exit STOP -35.448% → LOSS
