---
near_miss: "NM-1207"
symbol: "Joyride"
contract: "0xA7be17694CCC0b89F16fa2B6AD619CE4142F913a"
detected_at: "2026-12-16T20:30:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/68=1.06 (need >=2)"
margin_diff: -0.941
margin_diff_pct: -47.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.45
max_drawdown_pct: 0.0
chg_30m_pct: 22.45
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.026
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1207 Joyride

Coin: [[Joyride-a7be913a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/68=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $33,663 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/68=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.45%, max drawdown 0.0%, 30m change 22.45%, first touch TP, hypothetical exit TP 20.026% → WIN
