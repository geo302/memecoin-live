---
near_miss: "NM-1978"
symbol: "RATTLESNAK"
contract: "0x8a27adebc6f94171697d8acb0a5ffbf0cac6a3ac"
detected_at: "2026-12-18T20:42:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/54=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.425
chg_30m_pct: -0.315
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.1
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1978 RATTLESNAK

Coin: [[RATTLESNAK-8a27a3ac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/54=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212.13% (need +50..+300), 1h +212.13% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,000 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/54=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.425%, 30m change -0.315%, first touch SL, hypothetical exit STOP -17.1% → LOSS
