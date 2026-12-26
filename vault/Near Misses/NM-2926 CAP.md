---
near_miss: "NM-2926"
symbol: "CAP"
contract: "0xB200000000000000000000D00738b54462EEF781"
detected_at: "2026-12-20T20:16:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.26 (need >=0.82)"
margin_diff: -0.56
margin_diff_pct: -68.29
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.275
max_drawdown_pct: -44.18
chg_30m_pct: -44.18
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -45.063
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2926 CAP

Coin: [[CAP-b200f781]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.26 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.26 (need >=0.82)
- [[Rule F3]] PASS: liq $62,172 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/3=9.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.275%, max drawdown -44.18%, 30m change -44.18%, first touch SL, hypothetical exit STOP -45.063% → LOSS
