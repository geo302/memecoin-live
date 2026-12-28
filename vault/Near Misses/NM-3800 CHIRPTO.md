---
near_miss: "NM-3800"
symbol: "CHIRPTO"
contract: "0xce4bd196526e3e80Acdb8c9888DbFE434893fD35"
detected_at: "2026-12-23T05:07:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/58=1.36 (need >=2)"
margin_diff: -0.638
margin_diff_pct: -31.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.656
max_drawdown_pct: -0.669
chg_30m_pct: -0.669
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.636
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3800 CHIRPTO

Coin: [[CHIRPTO-ce4bfd35]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/58=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +293% (need +50..+300), 1h +293% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $45,272 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/58=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.656%, max drawdown -0.669%, 30m change -0.669%, first touch neither, hypothetical exit F6_TIME -2.636% → LOSS
