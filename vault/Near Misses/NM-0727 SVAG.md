---
near_miss: "NM-0727"
symbol: "SVAG"
contract: "0xb200000000000000000000496F399C30c268f241"
detected_at: "2026-12-15T01:34:08-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.507
margin_diff_pct: -61.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.302
max_drawdown_pct: -19.097
chg_30m_pct: 21.302
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.699
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0727 SVAG

Coin: [[SVAG-b200f241]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +61.39% (need +50..+300), 1h +105% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $25,572 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/13=3.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 21.302%, max drawdown -19.097%, 30m change 21.302%, first touch SL, hypothetical exit STOP -20.699% → LOSS
