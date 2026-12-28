---
near_miss: "NM-5140"
symbol: "BLASTED"
contract: "0xc577dff9e1cd667959ac73b9f8f9fff0055d921b"
detected_at: "2026-12-26T12:53:39-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.361
margin_diff_pct: -44.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.565
max_drawdown_pct: -26.239
chg_30m_pct: 33.565
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -27.699
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5140 BLASTED

Coin: [[BLASTED-c577921b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +107.86% (need +50..+300), 1h +107.86% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $26,259 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/16=2.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.565%, max drawdown -26.239%, 30m change 33.565%, first touch SL, hypothetical exit STOP -27.699% → LOSS
