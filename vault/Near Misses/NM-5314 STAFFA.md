---
near_miss: "NM-5314"
symbol: "STAFFA"
contract: "0xB200000000000000000000c3c3FdFDAC4DE7cD75"
detected_at: "2026-12-26T22:05:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/42=1.93 (need >=2)"
margin_diff: -0.071
margin_diff_pct: -3.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 107.596
max_drawdown_pct: -11.474
chg_30m_pct: 106.56
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.227
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5314 STAFFA

Coin: [[STAFFA-b200cd75]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/42=1.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +95.38% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $33,348 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/42=1.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 107.596%, max drawdown -11.474%, 30m change 106.56%, first touch SL, hypothetical exit STOP -13.227% → LOSS
