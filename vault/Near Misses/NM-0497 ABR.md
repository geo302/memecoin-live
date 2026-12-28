---
near_miss: "NM-0497"
symbol: "ABR"
contract: "0x3E132Bb4A938e83549fFBa66B9FA79fE46d88308"
detected_at: "2026-12-12T15:17:35-05:00"
failed_check: "F3"
failed_detail: "liq $18,108 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -1892
margin_diff_pct: -9.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 175.876
max_drawdown_pct: 0.0
chg_30m_pct: 57.376
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.049
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0497 ABR

Coin: [[ABR-3e138308]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $18,108 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +556% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] FAIL: liq $18,108 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 64/17=3.76 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 175.876%, max drawdown 0.0%, 30m change 57.376%, first touch TP, hypothetical exit TP 29.049% → WIN
