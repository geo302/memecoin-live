---
near_miss: "NM-2479"
symbol: "LOLCOIN"
contract: "0x84879E0a025dd9Eaa0d168aE86232e6759260a21"
detected_at: "2026-12-19T21:14:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/81=1.23 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 130218535253.535
max_drawdown_pct: 0.0
chg_30m_pct: 130218535253.535
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 127639950395.05
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2479 LOLCOIN

Coin: [[LOLCOIN-84870a21]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/81=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $43,095 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/81=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 130218535253.535%, max drawdown 0.0%, 30m change 130218535253.535%, first touch TP, hypothetical exit TP 127639950395.05% → WIN
