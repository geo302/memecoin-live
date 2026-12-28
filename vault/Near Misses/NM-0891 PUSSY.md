---
near_miss: "NM-0891"
symbol: "PUSSY"
contract: "0x47cA3310d638A54948B02Af326c9D5ab477BAA00"
detected_at: "2026-12-15T19:24:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/69=1.13 (need >=2)"
margin_diff: -0.87
margin_diff_pct: -43.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.628
max_drawdown_pct: 0.0
chg_30m_pct: 32.628
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.001
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0891 PUSSY

Coin: [[PUSSY-47caaa00]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/69=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $33,783 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/69=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.628%, max drawdown 0.0%, 30m change 32.628%, first touch TP, hypothetical exit TP 30.001% → WIN
