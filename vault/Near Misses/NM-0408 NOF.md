---
near_miss: "NM-0408"
symbol: "NOF"
contract: "0xdFa3FB0b3A933EA8e5c26f10CF7EaE50Db9833bB"
detected_at: "2026-12-11T02:35:18-05:00"
failed_check: "F1"
failed_detail: "5m +35.92% (need +50..+300), 1h +364% (need <= +3500)"
margin_diff: -14.08
margin_diff_pct: -28.16
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 384.984
max_drawdown_pct: -5.65
chg_30m_pct: 384.984
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.112
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0408 NOF

Coin: [[NOF-dfa333bb]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +35.92% (need +50..+300), 1h +364% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +35.92% (need +50..+300), 1h +364% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $23,958 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/21=2.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 384.984%, max drawdown -5.65%, 30m change 384.984%, first touch TP, hypothetical exit TP 33.112% → WIN
