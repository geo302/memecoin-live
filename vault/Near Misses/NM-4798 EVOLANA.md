---
near_miss: "NM-4798"
symbol: "EVOLANA"
contract: "0x880Dc37d403D62E79b98eD2825006966e3E49cac"
detected_at: "2026-12-25T17:56:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/59=1.36 (need >=2)"
margin_diff: -0.644
margin_diff_pct: -32.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.981
max_drawdown_pct: 0.0
chg_30m_pct: 41.981
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.169
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4798 EVOLANA

Coin: [[EVOLANA-880d9cac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/59=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $39,645 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/59=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 41.981%, max drawdown 0.0%, 30m change 41.981%, first touch TP, hypothetical exit TP 39.169% → WIN
