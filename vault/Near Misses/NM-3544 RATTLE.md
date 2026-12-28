---
near_miss: "NM-3544"
symbol: "RATTLE"
contract: "0xB200000000000000000000Cb1C514291198A591e"
detected_at: "2026-12-22T13:11:54-05:00"
failed_check: "F1"
failed_detail: "5m +40.52% (need +50..+300), 1h +331% (need <= +3500)"
margin_diff: -9.48
margin_diff_pct: -18.96
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 74.615
max_drawdown_pct: 0.0
chg_30m_pct: 51.968
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.326
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3544 RATTLE

Coin: [[RATTLE-b200591e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +40.52% (need +50..+300), 1h +331% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +40.52% (need +50..+300), 1h +331% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.33 (need >=0.82)
- [[Rule F3]] PASS: liq $32,327 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 102/51=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 74.615%, max drawdown 0.0%, 30m change 51.968%, first touch TP, hypothetical exit BREAKEVEN 0.326% → WIN
