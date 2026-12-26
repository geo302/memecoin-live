---
near_miss: "NM-1746"
symbol: "IQG"
contract: "0x27917cccAD0b8DC4556236B4FD566F6DdC865f0E"
detected_at: "2026-12-18T08:34:34-05:00"
failed_check: "F1"
failed_detail: "5m +31.33% (need +50..+300), 1h +347% (need <= +3500)"
margin_diff: -18.67
margin_diff_pct: -37.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 200.347
max_drawdown_pct: -1.25
chg_30m_pct: 122.11
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.912
hypothetical_outcome: "WIN"
smart_wallet_count: 49
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-1746 IQG

Coin: [[IQG-27915f0e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +31.33% (need +50..+300), 1h +347% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +31.33% (need +50..+300), 1h +347% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $20,791 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/40=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 200.347%, max drawdown -1.25%, 30m change 122.11%, first touch TP, hypothetical exit BREAKEVEN 0.912% → WIN
