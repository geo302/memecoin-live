---
near_miss: "NM-1093"
symbol: "RiskOn"
contract: "0xF3cED48fdd1a813416BE64886782Acf99eaAe6cb"
detected_at: "2026-12-16T11:45:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/58=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.129
max_drawdown_pct: 0.0
chg_30m_pct: 14.799
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.526
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1093 RiskOn

Coin: [[RiskOn-f3cee6cb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/58=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +138% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $30,375 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/58=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 21.129%, max drawdown 0.0%, 30m change 14.799%, first touch neither, hypothetical exit TIME_30M 12.526% → WIN
