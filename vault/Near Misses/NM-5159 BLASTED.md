---
near_miss: "NM-5159"
symbol: "BLASTED"
contract: "0x1F60615b312213f70CB6B91d7797e2000eC1c124"
detected_at: "2026-12-26T13:52:55-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.44 (need >=0.82)"
margin_diff: -0.384
margin_diff_pct: -46.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.129
max_drawdown_pct: 0.0
chg_30m_pct: 0.129
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.853
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5159 BLASTED

Coin: [[BLASTED-1f60c124]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.44 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.44 (need >=0.82)
- [[Rule F3]] PASS: liq $38,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/28=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.129%, max drawdown 0.0%, 30m change 0.129%, first touch neither, hypothetical exit F6_TIME -1.853% → LOSS
