---
near_miss: "NM-4032"
symbol: "ANTSCI"
contract: "0xB2000000000000000000003c3BA61599C15e9051"
detected_at: "2026-12-23T20:16:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.44 (need >=0.82)"
margin_diff: -0.377
margin_diff_pct: -45.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.272
max_drawdown_pct: -13.021
chg_30m_pct: 6.272
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.743
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4032 ANTSCI

Coin: [[ANTSCI-b2009051]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.44 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +297% (need +50..+300), 1h +297% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.44 (need >=0.82)
- [[Rule F3]] PASS: liq $45,683 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 39/3=13.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 6.272%, max drawdown -13.021%, 30m change 6.272%, first touch SL, hypothetical exit STOP -14.743% → LOSS
