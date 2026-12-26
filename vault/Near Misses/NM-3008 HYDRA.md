---
near_miss: "NM-3008"
symbol: "HYDRA"
contract: "0xfc70948b53d16D7ABfEa2D0cbB2e8c9D23F23A0b"
detected_at: "2026-12-21T02:12:34-05:00"
failed_check: "F3"
failed_detail: "liq $16,674 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3326
margin_diff_pct: -16.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.684
max_drawdown_pct: -97.208
chg_30m_pct: -97.208
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.918
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-3008 HYDRA

Coin: [[HYDRA-fc703a0b]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,674 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +69.61% (need +50..+300), 1h +3472% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 5.34 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,674 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 312/114=2.74 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 39.684%, max drawdown -97.208%, 30m change -97.208%, first touch TP, hypothetical exit TP 36.918% → WIN
