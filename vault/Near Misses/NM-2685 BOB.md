---
near_miss: "NM-2685"
symbol: "BOB"
contract: "0xc5637F6841D3E5B530197FEfE8451DF2aab3762d"
detected_at: "2026-12-20T08:15:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 138/118=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.206
max_drawdown_pct: 0.0
chg_30m_pct: 7.206
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.083
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2685 BOB

Coin: [[BOB-c563762d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 138/118=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +930% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.62 (need >=0.82)
- [[Rule F3]] PASS: liq $32,614 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 138/118=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.206%, max drawdown 0.0%, 30m change 7.206%, first touch neither, hypothetical exit F6_TIME 5.083% → WIN
