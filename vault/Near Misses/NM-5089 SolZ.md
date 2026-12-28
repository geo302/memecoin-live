---
near_miss: "NM-5089"
symbol: "SolZ"
contract: "0x9b1c40fd109a538FADcddE6369E99Dcb5fe49d0D"
detected_at: "2026-12-26T09:59:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/55=1.22 (need >=2)"
margin_diff: -0.782
margin_diff_pct: -39.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 84.819
max_drawdown_pct: 0.0
chg_30m_pct: 70.155
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.748
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5089 SolZ

Coin: [[SolZ-9b1c9d0d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/55=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $35,864 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/55=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 84.819%, max drawdown 0.0%, 30m change 70.155%, first touch TP, hypothetical exit TP 37.748% → WIN
