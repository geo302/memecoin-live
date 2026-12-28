---
near_miss: "NM-3692"
symbol: "SOLG"
contract: "0xDC07C1560a14822a3560134ab864F82146B529f5"
detected_at: "2026-12-22T22:17:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/50=1.32 (need >=2)"
margin_diff: -0.68
margin_diff_pct: -34.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.01
max_drawdown_pct: 0.0
chg_30m_pct: 5.663
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 3.57
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3692 SOLG

Coin: [[SOLG-dc0729f5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/50=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $38,404 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/50=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.01%, max drawdown 0.0%, 30m change 5.663%, first touch neither, hypothetical exit TIME_30M 3.57% → WIN
