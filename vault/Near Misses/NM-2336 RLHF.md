---
near_miss: "NM-2336"
symbol: "RLHF"
contract: "0xb20000000000000000000064B2FB326e2B987220"
detected_at: "2026-12-19T13:50:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.424
margin_diff_pct: -51.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 229.548
max_drawdown_pct: -21.434
chg_30m_pct: 224.58
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.989
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2336 RLHF

Coin: [[RLHF-b2007220]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +291% (need +50..+300), 1h +291% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $31,958 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/5=5.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 229.548%, max drawdown -21.434%, 30m change 224.58%, first touch SL, hypothetical exit STOP -22.989% → LOSS
