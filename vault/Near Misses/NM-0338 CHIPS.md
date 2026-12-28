---
near_miss: "NM-0338"
symbol: "CHIPS"
contract: "0x05e03B0a7EF416b38B02Ee2ce906e0e424dAc231"
detected_at: "2026-12-09T12:31:20-05:00"
failed_check: "F3"
failed_detail: "liq $19,510 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -490
margin_diff_pct: -2.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 616.283
max_drawdown_pct: -39.597
chg_30m_pct: 506.086
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -40.793
hypothetical_outcome: "LOSS"
smart_wallet_count: 13
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0338 CHIPS

Coin: [[CHIPS-05e0c231]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,510 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,510 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 27/9=3.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 616.283%, max drawdown -39.597%, 30m change 506.086%, first touch SL, hypothetical exit STOP -40.793% → LOSS
