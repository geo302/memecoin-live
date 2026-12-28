---
near_miss: "NM-5079"
symbol: "JAIL"
contract: "0x21D977a43a65374cB07f250dCaDD595Bd40EE886"
detected_at: "2026-12-26T09:28:13-05:00"
failed_check: "F1"
failed_detail: "5m +5852% (need +50..+300), 1h +5852% (need <= +3500)"
margin_diff: 5552.0
margin_diff_pct: 1850.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 240.937
max_drawdown_pct: -98.387
chg_30m_pct: -98.387
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.277
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5079 JAIL

Coin: [[JAIL-21d9e886]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +5852% (need +50..+300), 1h +5852% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +5852% (need +50..+300), 1h +5852% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.75 (need >=0.82)
- [[Rule F3]] PASS: liq $23,266 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 178/48=3.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 240.937%, max drawdown -98.387%, 30m change -98.387%, first touch TP, hypothetical exit TP 42.277% → WIN
