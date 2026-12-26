---
near_miss: "NM-4267"
symbol: "ANTSCI"
contract: "0xB200000000000000000000fa1249C22914BbD3be"
detected_at: "2026-12-24T09:01:46-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.35 (need >=0.82)"
margin_diff: -0.47
margin_diff_pct: -57.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 191.826
max_drawdown_pct: 0.0
chg_30m_pct: 147.873
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.045
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4267 ANTSCI

Coin: [[ANTSCI-b200d3be]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.35 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.35 (need >=0.82)
- [[Rule F3]] PASS: liq $25,708 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 41/16=2.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 191.826%, max drawdown 0.0%, 30m change 147.873%, first touch TP, hypothetical exit TP 25.045% → WIN
