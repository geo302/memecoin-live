---
near_miss: "NM-5244"
symbol: "Memecoin"
contract: "0x8C509DA1EB9528C56698576283a4a00F39f67112"
detected_at: "2026-12-26T18:04:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.54 (need >=0.82)"
margin_diff: -0.282
margin_diff_pct: -34.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 113.206
max_drawdown_pct: -1.527
chg_30m_pct: 113.206
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 108.984
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5244 Memecoin

Coin: [[Memecoin-8c507112]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.54 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +121% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.54 (need >=0.82)
- [[Rule F3]] PASS: liq $35,244 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/24=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 113.206%, max drawdown -1.527%, 30m change 113.206%, first touch TP, hypothetical exit TP 108.984% → WIN
