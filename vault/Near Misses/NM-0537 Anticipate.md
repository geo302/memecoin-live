---
near_miss: "NM-0537"
symbol: "Anticipate"
contract: "0xC324aa22513eEEf7eDb46Cc8538f108482E264A0"
detected_at: "2026-12-12T21:20:57-05:00"
failed_check: "F1"
failed_detail: "5m +471% (need +50..+300), 1h +471% (need <= +3500)"
margin_diff: 171.0
margin_diff_pct: 57.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.582
max_drawdown_pct: 0.0
chg_30m_pct: 12.439
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.213
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0537 Anticipate

Coin: [[Anticipate-c32464a0]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +471% (need +50..+300), 1h +471% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +471% (need +50..+300), 1h +471% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $22,817 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 63/31=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 16.582%, max drawdown 0.0%, 30m change 12.439%, first touch neither, hypothetical exit TIME_30M 10.213% → WIN
