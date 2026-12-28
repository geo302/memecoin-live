---
near_miss: "NM-3559"
symbol: "MONA"
contract: "0x43Fd27499Aa3e78F01787433945787535B81d9f3"
detected_at: "2026-12-22T14:13:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/61=1.28 (need >=2)"
margin_diff: -0.721
margin_diff_pct: -36.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.561
max_drawdown_pct: 0.0
chg_30m_pct: 32.561
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.577
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3559 MONA

Coin: [[MONA-43fdd9f3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/61=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $38,095 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/61=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.561%, max drawdown 0.0%, 30m change 32.561%, first touch TP, hypothetical exit TP 29.577% → WIN
