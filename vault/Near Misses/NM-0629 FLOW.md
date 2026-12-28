---
near_miss: "NM-0629"
symbol: "FLOW"
contract: "0xb20000000000000000000022902ADCC6585E3E50"
detected_at: "2026-12-13T11:45:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.41 (need >=0.82)"
margin_diff: -0.41
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 200.061
max_drawdown_pct: -8.257
chg_30m_pct: 187.995
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.734
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0629 FLOW

Coin: [[FLOW-b2003e50]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.41 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +91.45% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.41 (need >=0.82)
- [[Rule F3]] PASS: liq $29,223 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/15=2.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 200.061%, max drawdown -8.257%, 30m change 187.995%, first touch TP, hypothetical exit TP 23.734% → WIN
