---
near_miss: "NM-2976"
symbol: "BASEDUCK"
contract: "0xb200000000000000000000A371346A78949667F8"
detected_at: "2026-12-20T23:52:51-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.34 (need >=0.82)"
margin_diff: -0.482
margin_diff_pct: -58.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.984
max_drawdown_pct: 0.0
chg_30m_pct: 15.984
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.687
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2976 BASEDUCK

Coin: [[BASEDUCK-b20067f8]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.34 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.34 (need >=0.82)
- [[Rule F3]] PASS: liq $28,842 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 35/13=2.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.984%, max drawdown 0.0%, 30m change 15.984%, first touch neither, hypothetical exit TIME_30M 13.687% → WIN
