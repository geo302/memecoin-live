---
near_miss: "NM-4914"
symbol: "JAMES"
contract: "0x496932eF827DeA9E812e61236173c025Ecf9E03f"
detected_at: "2026-12-25T23:36:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/49=1.39 (need >=2)"
margin_diff: -0.612
margin_diff_pct: -30.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.868
max_drawdown_pct: 0.0
chg_30m_pct: 40.868
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.197
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4914 JAMES

Coin: [[JAMES-4969e03f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/49=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,605 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/49=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 40.868%, max drawdown 0.0%, 30m change 40.868%, first touch TP, hypothetical exit TP 35.197% → WIN
