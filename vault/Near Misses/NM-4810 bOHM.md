---
near_miss: "NM-4810"
symbol: "bOHM"
contract: "0x262D0dBF2Dda34A562D04fb1DC162e3ab859099e"
detected_at: "2026-12-25T18:36:13-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.67 (need >=0.82)"
margin_diff: -0.145
margin_diff_pct: -17.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 283.299
max_drawdown_pct: -11.935
chg_30m_pct: 186.191
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.679
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4810 bOHM

Coin: [[bOHM-262d099e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.67 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.67 (need >=0.82)
- [[Rule F3]] PASS: liq $21,074 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 31/14=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 283.299%, max drawdown -11.935%, 30m change 186.191%, first touch SL, hypothetical exit STOP -13.679% → LOSS
