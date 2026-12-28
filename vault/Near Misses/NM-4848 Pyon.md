---
near_miss: "NM-4848"
symbol: "Pyon"
contract: "0xA5656831bb332a18a44EF3a52Ab7dc62bf9B7DD5"
detected_at: "2026-12-25T20:27:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/59=1.32 (need >=2)"
margin_diff: -0.678
margin_diff_pct: -33.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.106
max_drawdown_pct: 0.0
chg_30m_pct: 22.106
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.688
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4848 Pyon

Coin: [[Pyon-a5657dd5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/59=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $42,848 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/59=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.106%, max drawdown 0.0%, 30m change 22.106%, first touch TP, hypothetical exit TP 19.688% → WIN
