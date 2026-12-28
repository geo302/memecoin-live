---
near_miss: "NM-5383"
symbol: "NEWEDEN"
contract: "0xB200000000000000000000D66b794014E223F12c"
detected_at: "2026-12-27T02:28:45-05:00"
failed_check: "F1"
failed_detail: "5m +18.15% (need +50..+300), 1h +185% (need <= +3500)"
margin_diff: -31.85
margin_diff_pct: -63.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 68.099
max_drawdown_pct: 0.0
chg_30m_pct: 68.099
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.025
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5383 NEWEDEN

Coin: [[NEWEDEN-b200f12c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +18.15% (need +50..+300), 1h +185% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +18.15% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 62/26=2.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 68.099%, max drawdown 0.0%, 30m change 68.099%, first touch TP, hypothetical exit TP 32.025% → WIN
