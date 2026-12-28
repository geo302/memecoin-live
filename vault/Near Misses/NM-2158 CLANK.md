---
near_miss: "NM-2158"
symbol: "CLANK"
contract: "0xB2000000000000000000000Fea98ae1a1f7F4895"
detected_at: "2026-12-19T05:14:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.445
margin_diff_pct: -54.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 114.906
max_drawdown_pct: 0.0
chg_30m_pct: 114.906
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.22
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2158 CLANK

Coin: [[CLANK-b2004895]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $40,038 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 29/7=4.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 114.906%, max drawdown 0.0%, 30m change 114.906%, first touch TP, hypothetical exit TP 37.22% → WIN
