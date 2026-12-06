---
near_miss: "NM-0081"
symbol: "CookingCat"
contract: "0xb200000000000000000000779F48f29Dad40fE01"
detected_at: "2026-12-01T08:18:23-05:00"
failed_check: "F3"
failed_detail: "liq $21,803 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -8197
margin_diff_pct: -27.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 102.464
max_drawdown_pct: -89.763
chg_30m_pct: -89.763
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.145
hypothetical_outcome: "WIN"
smart_wallet_count: 59
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0081 CookingCat

Coin: [[CookingCat-b200fe01]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $21,803 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +69.06% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] FAIL: liq $21,803 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 184/50=3.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 102.464%, max drawdown -89.763%, 30m change -89.763%, first touch TP, hypothetical exit BREAKEVEN 0.145% → WIN
