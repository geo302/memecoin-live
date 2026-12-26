---
near_miss: "NM-3202"
symbol: "RATTLE"
contract: "0xb20000000000000000000025e9584ed094352f03"
detected_at: "2026-12-21T16:01:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 390/265=1.47 (need >=2)"
margin_diff: -0.528
margin_diff_pct: -26.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.654
max_drawdown_pct: -18.56
chg_30m_pct: -17.728
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.526
hypothetical_outcome: "LOSS"
smart_wallet_count: 68
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3202 RATTLE

Coin: [[RATTLE-b2002f03]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 390/265=1.47 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.99% (need +50..+300), 1h +720% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.54 (need >=0.82)
- [[Rule F3]] PASS: liq $72,940 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 390/265=1.47 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 0.654%, max drawdown -18.56%, 30m change -17.728%, first touch SL, hypothetical exit STOP -13.526% → LOSS
