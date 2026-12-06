---
near_miss: "NM-0174"
symbol: "Marble"
contract: "0xBe605092b2E630aEcDFDA62FFD830069de8Da802"
detected_at: "2026-12-06T06:20:23-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.25 (need >=0.82)"
margin_diff: -0.572
margin_diff_pct: -69.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.923
max_drawdown_pct: 0.0
chg_30m_pct: 29.87
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.084
hypothetical_outcome: "LOSS"
smart_wallet_count: 31
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0174 Marble

Coin: [[Marble-be60a802]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.25 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +52.36% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.25 (need >=0.82)
- [[Rule F3]] PASS: liq $116,671 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/8=8.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 28.5%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 29.923%, max drawdown 0.0%, 30m change 29.87%, first touch TP, hypothetical exit F6_TIME -0.084% → LOSS
