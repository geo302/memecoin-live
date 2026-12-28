---
near_miss: "NM-3022"
symbol: "QUADRA"
contract: "0xb2000000000000000000000bAaFA83479B547Abe"
detected_at: "2026-12-21T03:23:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.504
margin_diff_pct: -61.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 100.936
max_drawdown_pct: -5.44
chg_30m_pct: 48.782
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.03
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3022 QUADRA

Coin: [[QUADRA-b2007abe]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $37,565 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/6=4.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 100.936%, max drawdown -5.44%, 30m change 48.782%, first touch TP, hypothetical exit TP 29.03% → WIN
