---
near_miss: "NM-4897"
symbol: "JAMES"
contract: "0x818c15a0f8272a2006B7A7Ad888eDd0A99113a9a"
detected_at: "2026-12-25T22:52:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/57=1.23 (need >=2)"
margin_diff: -0.772
margin_diff_pct: -38.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.702
max_drawdown_pct: -6.702
chg_30m_pct: 13.822
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.193
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4897 JAMES

Coin: [[JAMES-818c3a9a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/57=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $42,496 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/57=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 26.702%, max drawdown -6.702%, 30m change 13.822%, first touch TP, hypothetical exit TP 24.193% → WIN
