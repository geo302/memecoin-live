---
near_miss: "NM-2720"
symbol: "KIN3TIQ"
contract: "0xB20000000000000000000075556Bbd869D720129"
detected_at: "2026-12-20T10:13:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 432/306=1.41 (need >=2)"
margin_diff: -0.588
margin_diff_pct: -29.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.215
max_drawdown_pct: -89.004
chg_30m_pct: -89.004
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.379
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2720 KIN3TIQ

Coin: [[KIN3TIQ-b2000129]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 432/306=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +68.07% (need +50..+300), 1h +806% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.25 (need >=0.82)
- [[Rule F3]] PASS: liq $77,089 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 432/306=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 40.215%, max drawdown -89.004%, 30m change -89.004%, first touch TP, hypothetical exit TP 32.379% → WIN
