---
near_miss: "NM-0474"
symbol: "ENERGY"
contract: "0xB200000000000000000000b5BAB429F5BA093A90"
detected_at: "2026-12-12T12:00:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.355
margin_diff_pct: -43.29
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 148.124
max_drawdown_pct: -8.39
chg_30m_pct: 133.507
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.246
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0474 ENERGY

Coin: [[ENERGY-b2003a90]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $32,792 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 35/8=4.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 148.124%, max drawdown -8.39%, 30m change 133.507%, first touch TP, hypothetical exit TP 31.246% → WIN
