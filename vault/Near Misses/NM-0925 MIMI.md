---
near_miss: "NM-0925"
symbol: "MIMI"
contract: "0x9A5a402de18B1D7C0a210a05e1C81E4e5400F353"
detected_at: "2026-12-15T21:53:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/63=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.837
max_drawdown_pct: 0.0
chg_30m_pct: 36.899
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.088
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0925 MIMI

Coin: [[MIMI-9a5af353]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/63=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $32,956 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/63=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 38.837%, max drawdown 0.0%, 30m change 36.899%, first touch TP, hypothetical exit TP 36.088% → WIN
