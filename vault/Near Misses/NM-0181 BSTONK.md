---
near_miss: "NM-0181"
symbol: "BSTONK"
contract: "0x3D2277Fb0D25A9150bb4300f0581E4c236090777"
detected_at: "2026-12-06T09:07:27-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.192
margin_diff_pct: -23.41
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.64
max_drawdown_pct: 0.0
chg_30m_pct: 0.64
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.352
hypothetical_outcome: "LOSS"
smart_wallet_count: 38
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0181 BSTONK

Coin: [[BSTONK-3d220777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +89.5% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $21,368 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/44=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.64%, max drawdown 0.0%, 30m change 0.64%, first touch neither, hypothetical exit F6_TIME -1.352% → LOSS
