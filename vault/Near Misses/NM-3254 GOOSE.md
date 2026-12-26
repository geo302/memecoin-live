---
near_miss: "NM-3254"
symbol: "GOOSE"
contract: "0xB20000000000000000000095Ef53c7b77D9a7E68"
detected_at: "2026-12-21T19:34:40-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.347
margin_diff_pct: -42.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 120.849
max_drawdown_pct: -0.759
chg_30m_pct: 93.228
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.57
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3254 GOOSE

Coin: [[GOOSE-b2007e68]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +68.1% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $31,156 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 46/23=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 120.849%, max drawdown -0.759%, 30m change 93.228%, first touch TP, hypothetical exit TP 24.57% → WIN
