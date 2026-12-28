---
near_miss: "NM-5296"
symbol: "QPUMP"
contract: "0x569EE2911269Cb4E15688A04a36AcA2fa03E3FF0"
detected_at: "2026-12-26T21:02:02-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.424
margin_diff_pct: -51.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.866
max_drawdown_pct: 0.0
chg_30m_pct: 56.928
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.641
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5296 QPUMP

Coin: [[QPUMP-569e3ff0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $34,664 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 47/18=2.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 62.866%, max drawdown 0.0%, 30m change 56.928%, first touch TP, hypothetical exit TP 59.641% → WIN
