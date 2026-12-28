---
near_miss: "NM-0361"
symbol: "TWO"
contract: "0x1EF80f9F3fe1D5Cb772107AC066b8c568D726fdD"
detected_at: "2026-12-10T02:33:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.215
margin_diff_pct: -26.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.126
max_drawdown_pct: 0.0
chg_30m_pct: 8.618
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.468
hypothetical_outcome: "WIN"
smart_wallet_count: 47
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0361 TWO

Coin: [[TWO-1ef86fdd]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $21,660 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/41=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 9.126%, max drawdown 0.0%, 30m change 8.618%, first touch neither, hypothetical exit F6_TIME 6.468% → WIN
