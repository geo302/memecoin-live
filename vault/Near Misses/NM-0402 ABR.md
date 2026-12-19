---
near_miss: "NM-0402"
symbol: "ABR"
contract: "0x87d45e85b0E579525764C6A3aDd3c84E02b226B7"
detected_at: "2026-12-10T20:52:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.354
margin_diff_pct: -43.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 152.554
max_drawdown_pct: 0.0
chg_30m_pct: 95.109
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 72.201
hypothetical_outcome: "WIN"
smart_wallet_count: 4
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0402 ABR

Coin: [[ABR-87d426b7]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $31,709 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/11=4.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 152.554%, max drawdown 0.0%, 30m change 95.109%, first touch TP, hypothetical exit TP 72.201% → WIN
