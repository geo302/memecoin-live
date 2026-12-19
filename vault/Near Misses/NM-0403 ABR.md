---
near_miss: "NM-0403"
symbol: "ABR"
contract: "0x87d45e85b0E579525764C6A3aDd3c84E02b226B7"
detected_at: "2026-12-10T21:33:18-05:00"
failed_check: "F1"
failed_detail: "5m +10.38% (need +50..+300), 1h +437% (need <= +3500)"
margin_diff: -39.62
margin_diff_pct: -79.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.269
max_drawdown_pct: -18.112
chg_30m_pct: -18.112
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.592
hypothetical_outcome: "LOSS"
smart_wallet_count: 5
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0403 ABR

Coin: [[ABR-87d426b7]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +10.38% (need +50..+300), 1h +437% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +10.38% (need +50..+300), 1h +437% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $52,870 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 183/84=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 0.269%, max drawdown -18.112%, 30m change -18.112%, first touch SL, hypothetical exit F6_TIME -7.592% → LOSS
