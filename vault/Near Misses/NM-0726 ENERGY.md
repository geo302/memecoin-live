---
near_miss: "NM-0726"
symbol: "ENERGY"
contract: "0x1177CB98a6113cC253292aa4f4a5A3fde29309D1"
detected_at: "2026-12-15T01:18:53-05:00"
failed_check: "F1"
failed_detail: "5m +903% (need +50..+300), 1h +903% (need <= +3500)"
margin_diff: 603.0
margin_diff_pct: 201.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 102.465
max_drawdown_pct: -9.262
chg_30m_pct: 93.402
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.701
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0726 ENERGY

Coin: [[ENERGY-117709d1]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +903% (need +50..+300), 1h +903% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +903% (need +50..+300), 1h +903% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $29,372 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 72/35=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 102.465%, max drawdown -9.262%, 30m change 93.402%, first touch TP, hypothetical exit TP 32.701% → WIN
