---
near_miss: "NM-3592"
symbol: "zANT"
contract: "0x68FeD50b1B4c0b0C67e404A9aC9eF01ecC02805a"
detected_at: "2026-12-22T16:30:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/67=1.06 (need >=2)"
margin_diff: -0.94
margin_diff_pct: -47.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.532
max_drawdown_pct: 0.0
chg_30m_pct: 17.108
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.967
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3592 zANT

Coin: [[zANT-68fe805a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/67=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $36,942 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/67=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.532%, max drawdown 0.0%, 30m change 17.108%, first touch TP, hypothetical exit TP 26.967% → WIN
