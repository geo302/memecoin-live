---
near_miss: "NM-0195"
symbol: "ACR"
contract: "0x45672C54758DB14711A8f3732B380bBb862EEAEd"
detected_at: "2026-12-07T11:43:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/68=1.22 (need >=2)"
margin_diff: -0.779
margin_diff_pct: -38.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.955
max_drawdown_pct: -3.287
chg_30m_pct: 19.838
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.23
hypothetical_outcome: "WIN"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0195 ACR

Coin: [[ACR-4567eaed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/68=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +60.02% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $40,880 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/68=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 25.4%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 43.955%, max drawdown -3.287%, 30m change 19.838%, first touch TP, hypothetical exit TP 21.23% → WIN
