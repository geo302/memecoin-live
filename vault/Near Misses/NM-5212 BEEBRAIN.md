---
near_miss: "NM-5212"
symbol: "BEEBRAIN"
contract: "0x7dF7748D6557fED365A1DE0a67f18D1a8277A3f7"
detected_at: "2026-12-26T15:54:52-05:00"
failed_check: "F1"
failed_detail: "5m +363% (need +50..+300), 1h +363% (need <= +3500)"
margin_diff: 63.0
margin_diff_pct: 21.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.628
max_drawdown_pct: -7.252
chg_30m_pct: 16.628
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.318
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5212 BEEBRAIN

Coin: [[BEEBRAIN-7df7a3f7]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +363% (need +50..+300), 1h +363% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +363% (need +50..+300), 1h +363% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $22,097 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/25=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 16.628%, max drawdown -7.252%, 30m change 16.628%, first touch neither, hypothetical exit TIME_30M 14.318% → WIN
