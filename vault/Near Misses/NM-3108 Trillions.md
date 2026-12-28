---
near_miss: "NM-3108"
symbol: "Trillions"
contract: "0xb20000000000000000000026801167c471234f0D"
detected_at: "2026-12-21T10:06:38-05:00"
failed_check: "F1"
failed_detail: "5m +342% (need +50..+300), 1h +342% (need <= +3500)"
margin_diff: 42.0
margin_diff_pct: 14.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.524
max_drawdown_pct: 0.0
chg_30m_pct: 29.451
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.524
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3108 Trillions

Coin: [[Trillions-b2004f0d]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +342% (need +50..+300), 1h +342% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +342% (need +50..+300), 1h +342% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $35,691 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/29=2.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 51.524%, max drawdown 0.0%, 30m change 29.451%, first touch TP, hypothetical exit TP 48.524% → WIN
