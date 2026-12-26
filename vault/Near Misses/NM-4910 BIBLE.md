---
near_miss: "NM-4910"
symbol: "BIBLE"
contract: "0x11Ef451a83D7d4B88B5847d90af1d8cDE4e75109"
detected_at: "2026-12-25T23:26:01-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.498
margin_diff_pct: -60.73
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.214
max_drawdown_pct: -6.59
chg_30m_pct: 60.214
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.8
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4910 BIBLE

Coin: [[BIBLE-11ef5109]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $33,686 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 26/10=2.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 60.214%, max drawdown -6.59%, 30m change 60.214%, first touch TP, hypothetical exit TP 43.8% → WIN
