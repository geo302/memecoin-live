---
near_miss: "NM-0379"
symbol: "TWO"
contract: "0x408e477a7a9466E0dc08430c30A63BDD1715cF45"
detected_at: "2026-12-10T05:31:25-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.181
margin_diff_pct: -22.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.285
max_drawdown_pct: 0.0
chg_30m_pct: 11.285
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.082
hypothetical_outcome: "WIN"
smart_wallet_count: 46
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0379 TWO

Coin: [[TWO-408ecf45]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $21,218 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/42=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.285%, max drawdown 0.0%, 30m change 11.285%, first touch neither, hypothetical exit TIME_30M 9.082% → WIN
