---
near_miss: "NM-5349"
symbol: "Hedwig"
contract: "0x4cF43e8E9c040BDE0e44a6ECf9D4b8004ec7108d"
detected_at: "2026-12-26T23:53:10-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.67 (need >=0.82)"
margin_diff: -0.154
margin_diff_pct: -18.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.665
max_drawdown_pct: 0.0
chg_30m_pct: 62.665
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.444
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5349 Hedwig

Coin: [[Hedwig-4cf4108d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.67 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.67 (need >=0.82)
- [[Rule F3]] PASS: liq $37,937 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/32=2.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 62.665%, max drawdown 0.0%, 30m change 62.665%, first touch TP, hypothetical exit TP 59.444% → WIN
