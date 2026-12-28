---
near_miss: "NM-5115"
symbol: "Happyfeet"
contract: "0x795c26d72edf8afa6e9bbe811c633cdc349c3789"
detected_at: "2026-12-26T11:28:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.176
margin_diff_pct: -21.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.323
max_drawdown_pct: -48.122
chg_30m_pct: 58.05
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -49.15
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5115 Happyfeet

Coin: [[Happyfeet-795c3789]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +160.14% (need +50..+300), 1h +160.14% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $23,846 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 41/19=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 60.323%, max drawdown -48.122%, 30m change 58.05%, first touch SL, hypothetical exit STOP -49.15% → LOSS
