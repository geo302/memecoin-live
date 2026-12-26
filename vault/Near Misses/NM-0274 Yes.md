---
near_miss: "NM-0274"
symbol: "Yes"
contract: "0xC38Fd86CF1AfdC6d87ca4754Bbfab19388351777"
detected_at: "2026-12-08T09:03:46-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.219
margin_diff_pct: -26.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.657
max_drawdown_pct: 0.0
chg_30m_pct: 9.657
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.485
hypothetical_outcome: "WIN"
smart_wallet_count: 55
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0274 Yes

Coin: [[Yes-c38f1777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +100% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $20,847 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/45=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 9.657%, max drawdown 0.0%, 30m change 9.657%, first touch neither, hypothetical exit F6_TIME 7.485% → WIN
