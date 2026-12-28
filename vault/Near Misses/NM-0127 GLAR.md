---
near_miss: "NM-0127"
symbol: "GLAR"
contract: "0xeCa5fdBf87b58446A30C54637C53D10831Fb0d2F"
detected_at: "2026-12-04T06:24:27-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.20 (need >=0.82)"
margin_diff: -0.617
margin_diff_pct: -75.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.388
max_drawdown_pct: 0.0
chg_30m_pct: 24.388
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.105
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0127 GLAR

Coin: [[GLAR-eca50d2f]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.20 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +75.59% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.20 (need >=0.82)
- [[Rule F3]] PASS: liq $100,144 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/9=8.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 24.388%, max drawdown 0.0%, 30m change 24.388%, first touch TP, hypothetical exit TP 19.105% → WIN
