---
near_miss: "NM-5125"
symbol: "OWL"
contract: "0x3f73b0e7e4f2fdca97865268d44994a34d867b7b"
detected_at: "2026-12-26T12:02:39-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.49 (need >=0.82)"
margin_diff: -0.326
margin_diff_pct: -39.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 105.393
max_drawdown_pct: 0.0
chg_30m_pct: 105.393
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 101.326
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5125 OWL

Coin: [[OWL-3f737b7b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.49 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113.39% (need +50..+300), 1h +113.39% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.49 (need >=0.82)
- [[Rule F3]] PASS: liq $25,711 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 43/21=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 105.393%, max drawdown 0.0%, 30m change 105.393%, first touch TP, hypothetical exit TP 101.326% → WIN
