---
near_miss: "NM-5409"
symbol: "USOV"
contract: "0x94A81365aebe53Fbd2E215eEddff0C42bD11D532"
detected_at: "2026-12-27T16:21:31-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.192
margin_diff_pct: -23.41
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 374.178
max_drawdown_pct: -20.25
chg_30m_pct: 263.693
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.83
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5409 USOV

Coin: [[USOV-94a8d532]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $28,046 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 38/15=2.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 374.178%, max drawdown -20.25%, 30m change 263.693%, first touch SL, hypothetical exit STOP -21.83% → LOSS
