---
near_miss: "NM-3733"
symbol: "gooncoin"
contract: "0xB86E4346398582d3B1aa15dBDCBb8b1D92C35C5d"
detected_at: "2026-12-23T01:02:51-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.44
margin_diff_pct: -53.66
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.82
max_drawdown_pct: 0.0
chg_30m_pct: 28.633
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.227
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3733 gooncoin

Coin: [[gooncoin-b86e5c5d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $30,639 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/4=12.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.82%, max drawdown 0.0%, 30m change 28.633%, first touch TP, hypothetical exit TP 22.227% → WIN
