---
near_miss: "NM-0164"
symbol: "CRYPTO RESERVE AMERICAN"
contract: "0x00723079Ba882eE64Da2d4DE0bE0722cB7426953"
detected_at: "2026-12-06T03:51:36-05:00"
failed_check: "F1"
failed_detail: "5m +17.68% (need +50..+300)"
margin_diff: -32.32
margin_diff_pct: -64.64
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 88.53
max_drawdown_pct: -8.874
chg_30m_pct: 76.97
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.121
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0164 CRYPTORESERVEAMERICA

Coin: [[CRYPTORESERVEAMERICA-00726953]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +17.68% (need +50..+300)

## All checks
- [[Rule F1]] FAIL: 5m +17.68% (need +50..+300)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $21,127 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 84/39=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 88.53%, max drawdown -8.874%, 30m change 76.97%, first touch TP, hypothetical exit TP 45.121% → WIN
