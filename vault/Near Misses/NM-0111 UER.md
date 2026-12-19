---
near_miss: "NM-0111"
symbol: "UER"
contract: "0xB20000000000000000000037Da711F6fC7c5De9e"
detected_at: "2026-12-03T09:36:03-05:00"
failed_check: "F3"
failed_detail: "liq $28,783 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -1217
margin_diff_pct: -4.06
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.861
max_drawdown_pct: -20.72
chg_30m_pct: 53.777
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.29
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0111 UER

Coin: [[UER-b200de9e]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $28,783 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +91.6% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] FAIL: liq $28,783 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 46/23=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 54.861%, max drawdown -20.72%, 30m change 53.777%, first touch SL, hypothetical exit STOP -22.29% → LOSS
