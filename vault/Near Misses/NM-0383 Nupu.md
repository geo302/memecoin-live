---
near_miss: "NM-0383"
symbol: "Nupu"
contract: "0x411ce4170c6BECFBD131CD0323dbEDF21A4bc4D2"
detected_at: "2026-12-10T06:48:28-05:00"
failed_check: "F1"
failed_detail: "5m +20.56% (need +50..+300), 1h +416% (need <= +3500)"
margin_diff: -29.44
margin_diff_pct: -58.88
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 401.054
max_drawdown_pct: -6.326
chg_30m_pct: 381.286
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.153
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0383 Nupu

Coin: [[Nupu-411cc4d2]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +20.56% (need +50..+300), 1h +416% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +20.56% (need +50..+300), 1h +416% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $26,126 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/14=3.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 401.054%, max drawdown -6.326%, 30m change 381.286%, first touch TP, hypothetical exit TP 53.153% → WIN
