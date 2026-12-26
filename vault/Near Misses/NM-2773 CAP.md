---
near_miss: "NM-2773"
symbol: "CAP"
contract: "0xb200000000000000000000Dbf6b45EBd0b3B1622"
detected_at: "2026-12-20T12:34:44-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.501
margin_diff_pct: -61.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.086
max_drawdown_pct: -0.84
chg_30m_pct: 13.086
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.846
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2773 CAP

Coin: [[CAP-b2001622]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $26,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/8=3.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.086%, max drawdown -0.84%, 30m change 13.086%, first touch neither, hypothetical exit TIME_30M 10.846% → WIN
