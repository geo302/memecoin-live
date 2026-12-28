---
near_miss: "NM-0214"
symbol: "COOL"
contract: "0x18238e9caA921C05f17A1fEE334B9f0774C0346E"
detected_at: "2026-12-07T17:27:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 320/252=1.27 (need >=2)"
margin_diff: -0.73
margin_diff_pct: -36.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.485
max_drawdown_pct: -17.155
chg_30m_pct: -12.119
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.49
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0214 COOL

Coin: [[COOL-1823346e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 320/252=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.02% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.29 (need >=0.82)
- [[Rule F3]] PASS: liq $53,876 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 320/252=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 9.485%, max drawdown -17.155%, 30m change -12.119%, first touch SL, hypothetical exit F6_TIME -7.49% → LOSS
