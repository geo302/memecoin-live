---
near_miss: "NM-5291"
symbol: "QPUMP"
contract: "0x3204a7B339C8976436242e2A9f93b07D12512c99"
detected_at: "2026-12-26T20:56:52-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.58 (need >=0.82)"
margin_diff: -0.243
margin_diff_pct: -29.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.798
max_drawdown_pct: 0.0
chg_30m_pct: 24.798
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.327
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5291 QPUMP

Coin: [[QPUMP-32042c99]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.58 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.58 (need >=0.82)
- [[Rule F3]] PASS: liq $37,619 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/28=2.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 24.798%, max drawdown 0.0%, 30m change 24.798%, first touch TP, hypothetical exit TP 22.327% → WIN
