---
near_miss: "NM-4293"
symbol: "Fcc reward"
contract: "0xb2000000000000000000003262e39eDe2558cb82"
detected_at: "2026-12-24T10:33:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 285/204=1.40 (need >=2)"
margin_diff: -0.603
margin_diff_pct: -30.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.443
max_drawdown_pct: -23.782
chg_30m_pct: -8.867
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.449
hypothetical_outcome: "LOSS"
smart_wallet_count: 76
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4293 Fccreward

Coin: [[Fccreward-b200cb82]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 285/204=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.6% (need +50..+300), 1h +128% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.85 (need >=0.82)
- [[Rule F3]] PASS: liq $71,028 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 285/204=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 15.443%, max drawdown -23.782%, 30m change -8.867%, first touch SL, hypothetical exit STOP -15.449% → LOSS
