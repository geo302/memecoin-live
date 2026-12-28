---
near_miss: "NM-5388"
symbol: "EcoGPT"
contract: "0x4E6Be64D518312DC227aCdfC3a56967f7aC707d6"
detected_at: "2026-12-27T03:27:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/74=1.26 (need >=2)"
margin_diff: -0.743
margin_diff_pct: -37.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.866
chg_30m_pct: -9.866
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.651
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5388 EcoGPT

Coin: [[EcoGPT-4e6b07d6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/74=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +111% (need +50..+300), 1h +111% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $34,868 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/74=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.866%, 30m change -9.866%, first touch SL, hypothetical exit STOP -11.651% → LOSS
