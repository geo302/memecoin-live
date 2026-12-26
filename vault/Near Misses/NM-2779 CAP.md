---
near_miss: "NM-2779"
symbol: "CAP"
contract: "0xB2000000000000000000000848cb4629186c50C3"
detected_at: "2026-12-20T12:47:24-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.346
margin_diff_pct: -42.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 118.092
max_drawdown_pct: -2.335
chg_30m_pct: 97.419
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.38
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2779 CAP

Coin: [[CAP-b20050c3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +275% (need +50..+300), 1h +275% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $31,253 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 37/13=2.85 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 118.092%, max drawdown -2.335%, 30m change 97.419%, first touch TP, hypothetical exit TP 32.38% → WIN
