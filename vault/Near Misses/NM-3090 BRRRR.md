---
near_miss: "NM-3090"
symbol: "BRRRR"
contract: "0x23be2F0814611A97bbBB6CF14C351357ce883fd4"
detected_at: "2026-12-21T08:52:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 484/312=1.55 (need >=2)"
margin_diff: -0.449
margin_diff_pct: -22.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.662
max_drawdown_pct: -50.141
chg_30m_pct: -28.388
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.627
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3090 BRRRR

Coin: [[BRRRR-23be3fd4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 484/312=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +81.48% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.77 (need >=0.82)
- [[Rule F3]] PASS: liq $104,150 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 484/312=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 15.662%, max drawdown -50.141%, 30m change -28.388%, first touch SL, hypothetical exit STOP -15.627% → LOSS
