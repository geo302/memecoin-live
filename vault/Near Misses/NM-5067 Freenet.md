---
near_miss: "NM-5067"
symbol: "Freenet"
contract: "0x77f2fdD6Ac5C127Ab2458918338F5725f86F8Fa3"
detected_at: "2026-12-26T08:26:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.35 (need >=0.82)"
margin_diff: -0.473
margin_diff_pct: -57.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.098
max_drawdown_pct: 0.0
chg_30m_pct: 46.098
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.215
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5067 Freenet

Coin: [[Freenet-77f28fa3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.35 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.35 (need >=0.82)
- [[Rule F3]] PASS: liq $34,227 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/14=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 46.098%, max drawdown 0.0%, 30m change 46.098%, first touch TP, hypothetical exit TP 30.215% → WIN
