---
near_miss: "NM-0746"
symbol: "Frefall"
contract: "0xb2000000000000000000003F7A82DD55705C94B2"
detected_at: "2026-12-15T06:55:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.51
margin_diff_pct: -62.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.233
max_drawdown_pct: -8.76
chg_30m_pct: -2.058
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.997
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0746 Frefall

Coin: [[Frefall-b20094b2]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $29,582 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 31/12=2.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.233%, max drawdown -8.76%, 30m change -2.058%, first touch neither, hypothetical exit F6_TIME -3.997% → LOSS
