---
near_miss: "NM-4805"
symbol: "SLIDE"
contract: "0x40Da23459623683659E914bb45fF75944D252D0E"
detected_at: "2026-12-25T18:19:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/64=1.31 (need >=2)"
margin_diff: -0.688
margin_diff_pct: -34.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.194
max_drawdown_pct: 0.0
chg_30m_pct: 45.194
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.522
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4805 SLIDE

Coin: [[SLIDE-40da2d0e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/64=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $37,932 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/64=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 45.194%, max drawdown 0.0%, 30m change 45.194%, first touch TP, hypothetical exit TP 31.522% → WIN
