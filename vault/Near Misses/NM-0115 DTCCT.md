---
near_miss: "NM-0115"
symbol: "DTCCT"
contract: "0x0886eF0973e542a7176dAd63De56c91006Af4D1c"
detected_at: "2026-12-03T12:53:54-05:00"
failed_check: "F1"
failed_detail: "5m +13.41% (need +50..+150)"
margin_diff: -36.59
margin_diff_pct: -73.18
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.004
max_drawdown_pct: -39.268
chg_30m_pct: -39.248
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.007
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0115 DTCCT

Coin: [[DTCCT-08864d1c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +13.41% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +13.41% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 2.10 (need >=0.82)
- [[Rule F3]] PASS: liq $54,626 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 220/94=2.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 6.004%, max drawdown -39.268%, 30m change -39.248%, first touch SL, hypothetical exit STOP -13.007% → LOSS
