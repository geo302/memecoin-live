---
near_miss: "NM-0699"
symbol: "NEAR"
contract: "0xbE68a5d56fBb908999F1f0Af36488486A815d2c3"
detected_at: "2026-12-14T03:57:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.157
margin_diff_pct: -19.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 312.197
max_drawdown_pct: -35.928
chg_30m_pct: 298.565
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -37.197
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0699 NEAR

Coin: [[NEAR-be68d2c3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +739% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $31,820 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/14=3.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 312.197%, max drawdown -35.928%, 30m change 298.565%, first touch SL, hypothetical exit STOP -37.197% → LOSS
