---
near_miss: "NM-3963"
symbol: "ANTSCI"
contract: "0xD84935600c39F8eCbf4005d7A061A4c0aDb8E585"
detected_at: "2026-12-23T15:42:59-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.43 (need >=0.82)"
margin_diff: -0.395
margin_diff_pct: -48.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 224.204
max_drawdown_pct: 0.0
chg_30m_pct: 224.204
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.948
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3963 ANTSCI

Coin: [[ANTSCI-d849e585]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.43 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.43 (need >=0.82)
- [[Rule F3]] PASS: liq $25,940 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 34/11=3.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 224.204%, max drawdown 0.0%, 30m change 224.204%, first touch TP, hypothetical exit TP 35.948% → WIN
