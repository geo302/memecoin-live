---
near_miss: "NM-0128"
symbol: "ACR"
contract: "0xfC4ab399574e0948C29c0E2Ed81F144cB351df3B"
detected_at: "2026-12-04T08:01:59-05:00"
failed_check: "F3"
failed_detail: "liq $22,487 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -7513
margin_diff_pct: -25.04
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 290.607
max_drawdown_pct: -6.706
chg_30m_pct: 200.294
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.663
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0128 ACR

Coin: [[ACR-fc4adf3b]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $22,487 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +91.4% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] FAIL: liq $22,487 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 104/52=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 290.607%, max drawdown -6.706%, 30m change 200.294%, first touch TP, hypothetical exit TP 41.663% → WIN
