---
near_miss: "NM-5243"
symbol: "Damien"
contract: "0xa47D950F02dCbbEf8250D3e828F3f7f6ec3273Ed"
detected_at: "2026-12-26T18:04:15-05:00"
failed_check: "F1"
failed_detail: "5m +354% (need +50..+300), 1h +354% (need <= +3500)"
margin_diff: 54.0
margin_diff_pct: 18.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.957
max_drawdown_pct: 0.0
chg_30m_pct: 28.957
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.404
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5243 Damien

Coin: [[Damien-a47d73ed]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +354% (need +50..+300), 1h +354% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +354% (need +50..+300), 1h +354% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $21,842 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 82/35=2.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 28.957%, max drawdown 0.0%, 30m change 28.957%, first touch TP, hypothetical exit TP 26.404% → WIN
