---
near_miss: "NM-0112"
symbol: "ANTS"
contract: "0xF707833C1E3b0C36f1f1C31D3BA6427892D453d2"
detected_at: "2026-12-03T11:57:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 162/86=1.88 (need >=2)"
margin_diff: -0.116
margin_diff_pct: -5.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.145
max_drawdown_pct: -35.382
chg_30m_pct: 1.964
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -28.642
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0112 ANTS

Coin: [[ANTS-f70753d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 162/86=1.88 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +91.66% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 3.03 (need >=0.82)
- [[Rule F3]] PASS: liq $31,475 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 162/86=1.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 32.145%, max drawdown -35.382%, 30m change 1.964%, first touch SL, hypothetical exit STOP -28.642% → LOSS
