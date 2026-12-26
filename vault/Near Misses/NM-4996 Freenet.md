---
near_miss: "NM-4996"
symbol: "Freenet"
contract: "0x0A9126892F88a5632B85B04935BC394269B47104"
detected_at: "2026-12-26T04:16:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/79=1.05 (need >=2)"
margin_diff: -0.949
margin_diff_pct: -47.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.011
max_drawdown_pct: 0.0
chg_30m_pct: 36.011
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.317
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4996 Freenet

Coin: [[Freenet-0a917104]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/79=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $41,833 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/79=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 36.011%, max drawdown 0.0%, 30m change 36.011%, first touch TP, hypothetical exit TP 33.317% → WIN
