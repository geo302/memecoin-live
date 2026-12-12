---
near_miss: "NM-0263"
symbol: "你好"
contract: "0xB20000000000000000000040E4C269E01D83a7c6"
detected_at: "2026-12-08T05:43:41-05:00"
failed_check: "F1"
failed_detail: "5m +460% (need +50..+300), 1h +460% (need <= +3500)"
margin_diff: 160.0
margin_diff_pct: 53.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 234.568
max_drawdown_pct: 0.0
chg_30m_pct: 180.494
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.827
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0263 coin

Coin: [[coin-b200a7c6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +460% (need +50..+300), 1h +460% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +460% (need +50..+300), 1h +460% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $26,957 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/15=3.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 234.568%, max drawdown 0.0%, 30m change 180.494%, first touch TP, hypothetical exit TP 22.827% → WIN
