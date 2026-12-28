---
near_miss: "NM-5355"
symbol: "PERCOLATOR"
contract: "0x40D110e21F6499D443305A83AE7FB43b7101eb1B"
detected_at: "2026-12-27T00:26:10-05:00"
failed_check: "F1"
failed_detail: "5m +345% (need +50..+300), 1h +345% (need <= +3500)"
margin_diff: 45.0
margin_diff_pct: 15.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.31
max_drawdown_pct: 0.0
chg_30m_pct: 21.31
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.908
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5355 PERCOLATOR

Coin: [[PERCOLATOR-40d1eb1b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +345% (need +50..+300), 1h +345% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +345% (need +50..+300), 1h +345% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $21,628 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/37=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 21.31%, max drawdown 0.0%, 30m change 21.31%, first touch TP, hypothetical exit TP 18.908% → WIN
