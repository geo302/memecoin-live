---
near_miss: "NM-4894"
symbol: "JAMES"
contract: "0xdCbe16b8717DD94bE8202d53960DfEC1d52F3eB8"
detected_at: "2026-12-25T22:44:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/46=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.927
max_drawdown_pct: 0.0
chg_30m_pct: 46.927
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.852
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4894 JAMES

Coin: [[JAMES-dcbe3eb8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/46=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,934 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/46=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 46.927%, max drawdown 0.0%, 30m change 46.927%, first touch TP, hypothetical exit TP 19.852% → WIN
