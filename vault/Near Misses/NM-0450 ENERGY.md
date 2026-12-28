---
near_miss: "NM-0450"
symbol: "ENERGY"
contract: "0x84453F1408de6930338Cb6B4DF104428a20e8D62"
detected_at: "2026-12-12T00:55:19-05:00"
failed_check: "F1"
failed_detail: "5m +7.86% (need +50..+300), 1h +850% (need <= +3500)"
margin_diff: -42.14
margin_diff_pct: -84.28
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.64
max_drawdown_pct: 0.0
chg_30m_pct: 5.64
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.421
hypothetical_outcome: "LOSS"
smart_wallet_count: 61
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0450 ENERGY

Coin: [[ENERGY-84458d62]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +7.86% (need +50..+300), 1h +850% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +7.86% (need +50..+300), 1h +850% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.87 (need >=0.82)
- [[Rule F3]] PASS: liq $75,267 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 354/166=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 5.64%, max drawdown 0.0%, 30m change 5.64%, first touch neither, hypothetical exit F6_TIME -0.421% → LOSS
