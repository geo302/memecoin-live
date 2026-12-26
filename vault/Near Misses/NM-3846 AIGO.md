---
near_miss: "NM-3846"
symbol: "AIGO"
contract: "0x1e9EfAddfdB8670c0c6F082d433bECdAA5fe524f"
detected_at: "2026-12-23T08:12:29-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.185
margin_diff_pct: -22.56
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 94.334
max_drawdown_pct: 0.0
chg_30m_pct: 94.334
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.847
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3846 AIGO

Coin: [[AIGO-1e9e524f]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +1090% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $44,934 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/32=2.94 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 94.334%, max drawdown 0.0%, 30m change 94.334%, first touch TP, hypothetical exit TP 26.847% → WIN
