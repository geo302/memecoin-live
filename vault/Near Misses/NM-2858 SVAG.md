---
near_miss: "NM-2858"
symbol: "SVAG"
contract: "0x2D387bDD282B92c872A9543BB86d0519f60fAbb4"
detected_at: "2026-12-20T16:17:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 183/124=1.48 (need >=2)"
margin_diff: -0.524
margin_diff_pct: -26.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.276
max_drawdown_pct: -17.526
chg_30m_pct: 17.602
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.159
hypothetical_outcome: "LOSS"
smart_wallet_count: 45
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2858 SVAG

Coin: [[SVAG-2d38abb4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 183/124=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +80.11% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.05 (need >=0.82)
- [[Rule F3]] PASS: liq $37,335 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 183/124=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 32.276%, max drawdown -17.526%, 30m change 17.602%, first touch SL, hypothetical exit STOP -19.159% → LOSS
