---
near_miss: "NM-5205"
symbol: "HackerGPT"
contract: "0x1863c61628D028B95D4B7671BF97d17C7D9Dd113"
detected_at: "2026-12-26T15:38:48-05:00"
failed_check: "F1"
failed_detail: "5m +324% (need +50..+300), 1h +324% (need <= +3500)"
margin_diff: 24.0
margin_diff_pct: 8.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.957
max_drawdown_pct: -6.821
chg_30m_pct: 3.014
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.242
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5205 HackerGPT

Coin: [[HackerGPT-1863d113]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +324% (need +50..+300), 1h +324% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +324% (need +50..+300), 1h +324% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $21,145 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/31=2.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 40.957%, max drawdown -6.821%, 30m change 3.014%, first touch TP, hypothetical exit TP 21.242% → WIN
