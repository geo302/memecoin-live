---
near_miss: "NM-4402"
symbol: "PWORLD"
contract: "0xB200000000000000000000C6dEbfD75a6A9Ca23F"
detected_at: "2026-12-24T17:01:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.25 (need >=0.82)"
margin_diff: -0.574
margin_diff_pct: -70.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 85.212
max_drawdown_pct: -16.623
chg_30m_pct: 18.852
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.486
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4402 PWORLD

Coin: [[PWORLD-b200a23f]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.25 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +91.64% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.25 (need >=0.82)
- [[Rule F3]] PASS: liq $26,582 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/8=3.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 85.212%, max drawdown -16.623%, 30m change 18.852%, first touch TP, hypothetical exit TP 22.486% → WIN
