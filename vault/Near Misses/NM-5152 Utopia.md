---
near_miss: "NM-5152"
symbol: "Utopia"
contract: "0x72C6bfCBb9C753D4BEE24B0b56DF23Cb36AC6f8A"
detected_at: "2026-12-26T13:28:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.352
margin_diff_pct: -42.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 78.034
max_drawdown_pct: -12.882
chg_30m_pct: 78.034
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.607
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5152 Utopia

Coin: [[Utopia-72c66f8a]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $35,786 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/27=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 78.034%, max drawdown -12.882%, 30m change 78.034%, first touch SL, hypothetical exit STOP -14.607% → LOSS
