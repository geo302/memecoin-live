---
near_miss: "NM-3075"
symbol: "BASEDUCK"
contract: "0xb20000000000000000000002bD070433DA986cb6"
detected_at: "2026-12-21T07:41:43-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.77 (need >=0.82)"
margin_diff: -0.046
margin_diff_pct: -5.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 169.712
max_drawdown_pct: 0.0
chg_30m_pct: 143.353
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.614
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3075 BASEDUCK

Coin: [[BASEDUCK-b2006cb6]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.77 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.77 (need >=0.82)
- [[Rule F3]] PASS: liq $27,868 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/16=2.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 169.712%, max drawdown 0.0%, 30m change 143.353%, first touch TP, hypothetical exit TP 31.614% → WIN
