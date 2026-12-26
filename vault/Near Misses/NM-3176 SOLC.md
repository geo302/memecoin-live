---
near_miss: "NM-3176"
symbol: "SOLC"
contract: "0x0299Edaa1CB19DE73712558B8C30b7F84F0fD282"
detected_at: "2026-12-21T14:05:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/48=1.29 (need >=2)"
margin_diff: -0.708
margin_diff_pct: -35.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.034
max_drawdown_pct: -0.44
chg_30m_pct: 31.034
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.44
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3176 SOLC

Coin: [[SOLC-0299d282]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/48=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $34,778 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/48=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 31.034%, max drawdown -0.44%, 30m change 31.034%, first touch TP, hypothetical exit TP 28.44% → WIN
