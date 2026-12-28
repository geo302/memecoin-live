---
near_miss: "NM-4052"
symbol: "LEAR"
contract: "0xb2000000000000000000005397782c70EdFb8E67"
detected_at: "2026-12-23T21:33:40-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.45
margin_diff_pct: -54.88
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 123.355
max_drawdown_pct: -0.884
chg_30m_pct: 123.355
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.939
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4052 LEAR

Coin: [[LEAR-b2008e67]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +284% (need +50..+300), 1h +284% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $44,749 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/3=13.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 123.355%, max drawdown -0.884%, 30m change 123.355%, first touch TP, hypothetical exit TP 43.939% → WIN
