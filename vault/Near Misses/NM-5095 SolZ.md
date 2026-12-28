---
near_miss: "NM-5095"
symbol: "SolZ"
contract: "0x910f1986d8b142967292d9b35a3ce5682b69816c"
detected_at: "2026-12-26T10:12:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/39=1.41 (need >=2)"
margin_diff: -0.59
margin_diff_pct: -29.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.15
max_drawdown_pct: -18.668
chg_30m_pct: 46.15
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.279
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5095 SolZ

Coin: [[SolZ-910f816c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/39=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159.95% (need +50..+300), 1h +159.95% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $29,054 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/39=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 46.15%, max drawdown -18.668%, 30m change 46.15%, first touch SL, hypothetical exit STOP -20.279% → LOSS
